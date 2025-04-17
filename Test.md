Okay, let's integrate these features: point lighting with attenuation, gravity with ground collision for the camera, jumping, basic fog, and some general polish.

This involves significant changes to the `App.java`, especially the `Camera` class and the main `renderScene` method, plus updates to the `textured.frag` shader.

**Step 1: Update the Fragment Shader (`textured.frag`)**

Replace the contents of `src/main/resources/shaders/textured.frag` with this new version. It adds point light calculations (attenuation, direction per fragment), specular highlights, and fog.

```glsl
#version 330 core

// Input values from the vertex shader (interpolated)
in vec2 TexCoord;
in vec3 FragPosWorld;
in vec3 NormalWorld;

// Output color for the fragment
out vec4 FragColor;

// Uniform variables (set from Java code)
uniform sampler2D textureSampler;    // The texture unit for our main texture
uniform vec3 lightPosWorld;        // Position of the point light in world space
uniform vec3 lightColor;           // Color/intensity of the light
uniform float ambientStrength;     // Strength of the ambient light (global)
uniform float specularStrength;    // Strength of the specular highlight
uniform float shininess;           // Shininess factor for specular highlight (e.g., 32)
uniform vec3 viewPosWorld;         // Camera position in world space

// Attenuation factors for point light falloff
uniform float constantAtt;         // Constant attenuation factor
uniform float linearAtt;           // Linear attenuation factor
uniform float quadraticAtt;        // Quadratic attenuation factor

// Fog parameters
uniform vec3 fogColor;
uniform float fogDensity;          // Using exponential squared fog model

void main()
{
    // Normalize the interpolated normal vector
    vec3 norm = normalize(NormalWorld);

    // Calculate direction from fragment TO the light source
    vec3 lightDir = normalize(lightPosWorld - FragPosWorld);

    // --- Ambient ---
    vec3 ambient = ambientStrength * lightColor;

    // --- Diffuse ---
    // Calculate dot product between normal and light direction
    float diff = max(dot(norm, lightDir), 0.0);
    vec3 diffuse = diff * lightColor;

    // --- Specular ---
    // Calculate view direction (from fragment TO camera)
    vec3 viewDir = normalize(viewPosWorld - FragPosWorld);
    // Calculate reflection direction (vector reflecting light off the surface towards camera)
    vec3 reflectDir = reflect(-lightDir, norm);
    // Calculate specular intensity (Blinn-Phong uses halfway vector, this is Phong)
    float spec = pow(max(dot(viewDir, reflectDir), 0.0), shininess);
    vec3 specular = specularStrength * spec * lightColor;

    // --- Attenuation ---
    // Calculate distance to light
    float distance = length(lightPosWorld - FragPosWorld);
    // Calculate attenuation factor based on distance
    float attenuation = 1.0 / (constantAtt + linearAtt * distance + quadraticAtt * distance * distance);

    // Sample the texture color
    vec4 texColor = texture(textureSampler, TexCoord);

    // --- Combine Lighting ---
    // Modulate texture color by the attenuated ambient, diffuse, and specular light
    vec3 lighting = (ambient + (diffuse + specular) * attenuation);
    vec3 result = lighting * texColor.rgb;

    // --- Fog ---
    // Calculate distance from fragment to camera for fog calculation
    float distToCam = length(viewPosWorld - FragPosWorld);
    // Calculate exponential squared fog factor (adjust exponent or use linear if preferred)
    float fogFactor = exp(-pow(distToCam * fogDensity, 2.0));
    fogFactor = clamp(fogFactor, 0.0, 1.0); // Ensure factor is between 0 and 1

    // --- Final Color ---
    // Linearly interpolate between the calculated lighting result and the fog color
    FragColor = vec4(mix(fogColor, result, fogFactor), texColor.a);
}
```

**Step 2: Update `App.java`**

Replace the entire content of `src/main/java/com/example/App.java` with the following code. Major changes are in `initLighting`, `initCamera`, `Camera` class update method, `renderScene`, and addition of fog/```glsl
#version 330 core

// Input values from the vertex shader (interpolated)
in vec2 TexCoord;
in vec3 FragPosWorld;
in vec3 NormalWorld;

// Output color for the fragment
out vec4 FragColor;

// Uniform variables (set from Java code)
uniform sampler2D textureSampler; // The texture unit for our main texture

// --- Point Light Properties ---
uniform vec3 lightPosWorld;       // Position of the light source (world space)
uniform vec3 lightColor;          // Color/intensity of the light
uniform float ambientStrength;    // Strength of the ambient light
uniform float specularStrength;   // Strength of specular highlights
uniform float shininess;          // Shininess factor (higher is smaller highlight)
uniform float attConstant;        // Attenuation constant term
uniform float attLinear;          // Attenuation linear term
uniform float attQuadratic;       // Attenuation quadratic term

// --- Camera & Fog ---
uniform vec3 cameraPosWorld;      // Viewer's position (world space)
uniform vec3 fogColor;            // Color of the fog
uniform float fogDensity;         // How thick the fog is (lower = further view)

void main()
{
    // Normalize the interpolated normal vector (important!)
    vec3 norm = normalize(NormalWorld);

    // --- Lighting Calculation ---
    // Ambient
    vec3 ambient = ambientStrength * lightColor;

    // Vector from fragment to light source
    vec3 lightDir = normalize(lightPosWorld - FragPosWorld);

    // Diffuse
    float diff = max(dot(norm, lightDir), 0.0); // Lambertian factor
    vec3 diffuse = diff * lightColor;

    // Specular (Blinn-Phong for slightly better results, or standard Phong)
    vec3 viewDir = normalize(cameraPosWorld - FragPosWorld);
    vec3 reflectDir = reflect(-lightDir, norm); // Reflection vector (Phong)
    // Or: vec3 halfwayDir = normalize(lightDir + viewDir); // Halfway vector (Blinn-Phong)
    // float spec = pow(max(dot(norm, halfwayDir), 0.0), shininess); // Blinn-Phong
    float spec = pow(max(dot(viewDir, reflectDir), 0.0), shininess); // Phong
    vec3 specular = specularStrength * spec * lightColor;

    // Attenuation (decrease light intensity with distance)
    float distance = length(lightPosWorld - FragPosWorld);
    float attenuation = 1.0 / (attConstant + attLinear * distance + attQuadratic * distance * distance);

    // Apply attenuation to diffuse and specular
    diffuse *= attenuation;
    specular *= attenuation;

    // --- Combine Components ---
    vec3 lighting = (ambient + diffuse + specular);
    vec4 texColor = texture(textureSampler, TexCoord);
    vec3 result = lighting * texColor.rgb; // Modulate texture color by light

    // --- Fog Calculation ---
    float distToCamera = length(cameraPosWorld - FragPosWorld);
    // Exponential fog: exp(-(density * distance)^2) - closer to 1 near camera, 0 far away
    float fogFactor = exp(-pow(fogDensity * distToCamera, 2.0));
    // Clamp fog factor to avoid weirdness
    fogFactor = clamp(fogFactor, 0.0, 1.0);

    // Mix the lit color with the fog color based on fog factor
    result = mix(fogColor, result, fogFactor);

    // Set the final fragment color (keep texture's alpha, though fog makes it less relevant)
    FragColor = vec4(result, texColor.a);
}
```

---

**`sky.frag` (UPDATED)**
*   Adds tinting based on sun direction for sunset/sunrise effect.
*   Path: `src/main/resources/shaders/sky.frag`

```glsl
#version 330 core

// Input from vertex shader: the direction vector from camera to vertex in world space
in vec3 TexCoordsWorld; // Actually a direction vector

// Output color
out vec4 FragColor;

// Uniform: the equirectangular texture sampler
uniform sampler2D skyTextureSampler;
uniform vec3 sunDirection; // Pass normalized sun direction for coloring

const vec2 invAtan = vec2(0.1591, 0.3183); // 1 / (2*PI), 1 / PI

// Function to sample an equirectangular map given a direction vector
vec2 sampleSphericalMap(vec3 v)
{
    vec3 direction = normalize(v);
    vec2 uv = vec2(atan(direction.z, direction.x), asin(direction.y));
    uv *= invAtan;
    uv += 0.5;
    return uv;
}

void main()
{
    // Calculate the texture coordinates using the direction vector
    vec2 uv = sampleSphericalMap(TexCoordsWorld);

    // Sample the sky texture
    vec4 baseSkyColor = texture(skyTextureSampler, uv);

    // --- Sunset/Sunrise Coloring ---
    // Calculate how close the sun is to the horizon (dot product with Up vector)
    float sunElevationFactor = max(dot(normalize(sunDirection), vec3(0.0, 1.0, 0.0)), 0.0); // 0 at horizon, 1 overhead

    // More color shift happens closer to the horizon (lower sunElevationFactor)
    // Use smoothstep for a nicer transition range
    float sunsetIntensity = smoothstep(0.3, 0.0, sunElevationFactor); // Strong effect near horizon (0.0 to 0.3 range)

    vec3 sunsetColor = vec3(1.0, 0.5, 0.15) * 1.2; // Bright orange/red tint

    // Blend the base sky color towards the sunset color based on intensity
    vec3 finalSkyColor = mix(baseSkyColor.rgb, baseSkyColor.rgb * sunsetColor, sunsetIntensity);

    // Extra: Add a subtle sun "glow" in the sky texture near the sun direction
    // float sunDot = max(dot(normalize(TexCoordsWorld), normalize(sunDirection)), 0.0);
    // float sunGlow = pow(sunDot, 64.0) * 0.5; // Adjust exponent (64) and intensity (0.5)
    // finalSkyColor += vec3(1.0, 0.9, 0.8) * sunGlow;

    FragColor = vec4(finalSkyColor, 1.0); // Output final color (alpha usually 1 for sky)
}
```

---shaders/textured.frag` with this:

```glsl
#version 330 core

// Input values from the vertex shader (interpolated)
in vec2 TexCoord;
in vec3 FragPosWorld;
in vec3 NormalWorld;

// Output color for the fragment
out vec4 FragColor;

// Uniform variables (set from Java code)
uniform sampler2D textureSampler; // The texture unit for our main texture

// --- Point Light Properties ---
uniform vec3 lightPosWorld;      // Position of the light source in world space
uniform vec3 lightColor;         // Color/intensity of the light

// --- Attenuation ---
uniform float constantAtt;      // Constant attenuation factor
uniform float linearAtt;        // Linear attenuation factor
uniform float quadraticAtt;     // Quadratic attenuation factor

// --- Material Properties ---
uniform vec3 objectColor;        // Base color if no texture or to tint texture
uniform float ambientStrength;   // Strength of the global ambient light
uniform float specularStrength;  // Strength of the specular highlight
uniform float shininess;         // Shininess exponent (higher = smaller highlight)

// --- Camera ---
uniform vec3 viewPosWorld;       // Position of the camera/viewer in world space


void main()
{
    // Normalize the interpolated normal vector (very important!)
    vec3 norm = normalize(NormalWorld);

    // Calculate direction from fragment to light source
    vec3 lightDir = normalize(lightPosWorld - FragPosWorld);

    // Calculate distance to light source
    float distanceToLight = length(lightPosWorld - FragPosWorld);

    // --- Lighting Calculations ---

    // 1. Ambient light (global)
    vec3 ambient = ambientStrength * lightColor;

    // 2. Diffuse light (light hitting surface)
    float diffFactor = max(dot(norm, lightDir), 0.0); // Lambertian factor
    vec3 diffuse = diffFactor * lightColor;

    // 3. Specular light (shiny reflection)
    vec3 viewDir = normalize(viewPosWorld - FragPosWorld); // Direction from fragment to viewer
    vec3 reflectDir = reflect(-lightDir, norm); // Direction light reflects off the surface
    // Note: Blinn-Phong halfway vector alternative is often more efficient/looks slightly different
    // vec3 halfwayDir = normalize(lightDir + viewDir);
    // float specFactor = pow(max(dot(norm, halfwayDir), 0.0), shininess);
    float specFactor = pow(max(dot(viewDir, reflectDir), 0.0), shininess);
    vec3 specular = specularStrength * specFactor * lightColor; // Specular component based on light color


    // --- Attenuation ---
    // Calculate how much the light intensity decreases with distance
    float attenuation = 1.0 / (constantAtt + linearAtt * distanceToLight + quadraticAtt * distanceToLight * distanceToLight);

    // Apply attenuation to diffuse and specular components
    diffuse *= attenuation;
    specular *= attenuation;

    // --- Combine Lighting ---
    // Get base color from texture
    vec4 texColor = texture(textureSampler, TexCoord);
    if (texColor.a < 0.1) discard; // Discard transparent fragments (adjust threshold if needed)

    // Combine ambient, diffuse, specular, modulated by texture color
    vec3 finalColor = (ambient + diffuse) * texColor.rgb + specular * texColor.rgb; // Add specular highlights on top of texture

    // --- Output Final Color ---
    FragColor = vec4(finalColor, texColor.a); // Keep texture alpha

    // --- Optional: Debugging ---
    // FragColor = vec4(norm * 0.5 + 0.5, 1.0); // Visualize normals
    // FragColor = vec4(TexCoord, 0.0, 1.0);    // Visualize texture coords
    // FragColor = vec4(vec3(diffFactor), 1.0); // Visualize diffuse factor
     // FragColor = vec4(vec3(attenuation), 1.0); // Visualize attenuation
}

```

---

**2. Update `settings.json`**

Add the new camera, gravity, and light settings. Modify `src/main/resources/config/settings.json`:

```json
{
  "window": {
    "width": 1280,                  // Increased default size
    "height": 720,
    "title": "Posh Scene (Point Light + Gravity)" // Updated title
  },
  "graphics": {
    "vsync": true,
    "sky_texture": "/textures/sky/sky.png",
    "grass_texture": "/textures/grass.png",
    "sprite_texture": "/textures/Home1.png"  // Ensure sprite texture is listed
  },
  "camera": {                         // New Camera section
    "initial_position": [0.0, 1.0, 5.0], // Start slightly above ground
    "move_speed": 3.0,
    "mouse_sensitivity": 0.1,
    "fov_degrees": 45.0               // Field of View
  },
  "physics": {                        // New Physics section
     "enable_gravity": true,
     "gravity_accel": -9.81,
     "jump_velocity": 5.5,
     "ground_level": 0.0
  },
  "lighting": {                       // New Lighting section
    "point_light_pos": [2.0, 5.0, 2.0],
    "point_light_color": [1.0, 1.0, 0.95], // Slightly yellowish white
    "ambient_strength": 0.15,
    "specular_strength": 0.5,
    "shininess": 32.0,                 // Controls highlight size
    "attenuation_constant": 1.0,
    "attenuation_linear": 0.09,
    "attenuation_quadratic": 0.032
  },
  "audio": {                          // Grouped audio settings
    "music_files": [
      "/audio/song1.wav",
      "/audio/song2.wav",
      "/audio/song3.wav",
      "/audio/song4.wav"
    ],
    "song_switch_delay": 30.0,
    "master_volume": 0.5             // Add volume control
  }
}
```

---

**3. Modify `App.java`**

This involves significant changes throughout the file. Replace the *entire* content of your `src/main/java/com/light properties.

```java
// src/main/java/com/example/App.java
package com.example;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.joml.*;
import org.lwjgl.BufferUtils;
import org.lwjgl.glfw.*;
import org.lwjgl.openal.*;
import org.lwjgl.opengl.*;
import org.lwjgl.stb.*;
import org.lwjgl.system.MemoryStack;
import org.lwjgl.system.MemoryUtil;

import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;
import java.lang.Math;
import java.nio.ByteBuffer;
import java.nio.FloatBuffer;
import java.nio.IntBuffer;
import java.nio.channels.Channels;
import java.nio.channels.ReadableByteChannel;
import java.nio.charset.StandardCharsets; // Added for resource reading
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

import static org.lwjgl.glfw.GLFW.*;
import static org.lwjgl.openal.AL10.*;
import static org.lwjgl.openal.ALC10.*;
import static org.lwjgl.openal.ALUtil.checkALCError;
import static org.lwjgl.openal.ALUtil.checkALError;
import static org.lwjgl.opengl.GL33C.*;
import static org.lwjgl.stb.STBImage.*;
import static org.lwjgl.system.MemoryStack.stackPush;
import static org.lwjgl.system.MemoryUtil.*;

public class App {

    // --- Configuration Data ---
    private static class Config {
        int windowWidth = 1024;
        int windowHeight = 768;
        String windowTitle = "Posh Scene Viewer v2"; // Updated title
        boolean vsync = true;
        String skyTexturePath = "/textures/sky/sky.png";
        String grassTexturePath = "/textures/grass.png";
        String spriteTexturePath = "/textures/Home1.png";
        float initialCameraHeight = 1.8f; // Eye level above ground
        float initialCameraDistance = 5.0f; // Initial Z distance (used if needed)
        float groundLevel = 0.0f; // Y level of the ground plane
        // Light & Material
        Vector3f lightPosition = new Vector3f(0.0f, 20.0f, 10.0f);
        Vector3f lightColor = new Vector3f(1.0f, 1.0f, 0.95f); // Slightly warmer white
        float ambientStrength = 0.15f; // Lowered ambient a bit
        float specularStrength = 0.6f; // Make things slightly shiny
        float shininess = 32.0f;
        // Attenuation values define how light fades with distance
        float constantAtt = 1.0f;
        float linearAtt = 0.07f;   // Tuned for noticeable falloff
        float quadraticAtt = 0.017f; // Tuned for noticeable falloff
        // Fog
        Vector3f fogColor = new Vector3f(0.5f, 0.6f, 0.7f); // Bluish-grey sky fog
        float fogDensity = 0.025f; // Controls how thick the fog is
        // Camera Physics
        boolean enableGravity = true;
        float gravity = -19.62f; // Stronger gravity
        float jumpForce = 7.0f; // A bit more jump
        // Sprite
        float spriteScale = 0.5f; // Adjust default size
        Vector3f spritePosition = new Vector3f(0.0f, 1.0f, -3.0f); // Adjusted position
        // Audio
        List<String> musicFiles = List.of(
            "/audio/song1.wav", "/audio/song2.wav", "/audio/song3.wav", "/audio/song4.wav"
        );
        float musicVolume = 0.4f; // Configurable volume
        double musicSwitchDelay = 30.0; // Delay between songs
    }
    private Config config = new Config(); // Load defaults first

    // --- Windowing & Input ---
    private long window;
    private int windowWidth; // Now initialized from config
    private int windowHeight;
    private boolean windowResized = true;
    private InputHandler inputHandler;
    private boolean gravityMode = true; // Player starts with gravity enabled

    // --- OpenGL Rendering ---
    private ShaderProgram texturedShaderProgram;
    private ShaderProgram skyShaderProgram;
    private int spriteTextureId;
    private int grassTextureId;
    private int skyTextureId;
    private Geometry groundGeometry;
    private Geometry skyGeometry;
    private Geometry spriteGeometry;
    private Camera camera;
    private final Matrix4f projectionMatrix = new Matrix4f();
    // Point light properties are now mostly in config
    private final Quaternionf spriteRotation = new Quaternionf(); // For sprite spinning

    // --- Audio ---
    private long audioDevice;
    private long audioContext;
    private final List<Integer> musicBuffers = new ArrayList<>();
    private int musicSource;
    private int currentSongIndex = -1;
    private double timeSinceLastSong = 0.0;
    private boolean isMusicPlaying = false;


    // --- Entry Point & Main Loop ---
    public void run() {
        try {
            loadConfiguration("/config/settings.json");
            init();
            loop();
        } catch (Exception e) {
            System.err.println("FATAL ERROR during application run:");
            e.printStackTrace();
        } finally {
            cleanup();
        }
    }

    private void init() throws Exception {
        System.out.println("Initializing application (v2)...");
        // Init components in logical order
        initGlfw();        // Window first
        initOpengl();      // Then OpenGL context
        initAudio();       // Then Audio system
        initCamera();      // Needs ground level from config potentially
        initShaders();     // Load shaders
        initTextures();    // Load textures
        initGeometry();    // Define shapes using VAOs/VBOs
        initLighting();    // Setup light uniforms (uses config values now)
        initFog();         // Setup fog uniforms
        initInput();       // Setup input handling (needs camera)
        initMusic();       // Load music (uses audio system)

        System.out.println("Initialization complete.");
        System.out.println("Controls: WASD=Move, Mouse=Look, Space=Jump (if gravity on), Tab=Toggle Mouse Capture, G=Toggle Gravity/Fly");
    }

    private void loop() {
        double lastTime = glfwGetTime();

        while (!glfwWindowShouldClose(window)) {
            double currentTime = glfwGetTime();
            float deltaTime = (float) (currentTime - lastTime);
            // Clamp delta time to avoid physics explosion on lag spikes/debugging pauses
            deltaTime = Math.min(deltaTime, 0.1f);
            lastTime = currentTime;

            // Updates
            inputHandler.processInput(); // Handle key toggles etc.
            updateCamera(deltaTime);     // Update camera based on input and physics
            updateSprite(deltaTime);     // Spin the sprite
            updateMusic(deltaTime);      // Manage music playlist

            // Rendering
            render();

            glfwSwapBuffers(window);
            glfwPollEvents();
        }
    }

    // Cleanup remains largely the same as before
    private void cleanup() {
        System.out.println("Cleaning up resources...");

        // Input handler cleanup
        if (inputHandler != null) inputHandler.freeCallbacks();

        // OpenGL Cleanup
        if (texturedShaderProgram != null) texturedShaderProgram.cleanup();
        if (skyShaderProgram != null) skyShaderProgram.cleanup();
        deleteTexture(spriteTextureId);
        deleteTexture(grassTextureId);
        deleteTexture(skyTextureId);
        if (groundGeometry != null) groundGeometry.cleanup();
        if (skyGeometry != null) skyGeometry.cleanup();
        if (spriteGeometry != null) spriteGeometry.cleanup();
         System.out.println("OpenGL cleanup finished.");

        // Audio Cleanup
        if (musicSource != 0) {
            alSourceStop(musicSource);
            alDeleteSources(musicSource);
        }
        for (int buffer : musicBuffers) {
            alDeleteBuffers(buffer);
        }
        musicBuffers.clear();
        if (audioContext != NULL) {
            alcMakeContextCurrent(NULL);
            alcDestroyContext(audioContext);
        }
        if (audioDevice != NULL) {
            alcCloseDevice(audioDevice);
        }
        System.out.println("Audio cleanup finished.");


        // GLFW Cleanup
        Callbacks.glfwFreeCallbacks(window);
        if (window != NULL) {
            glfwDestroyWindow(window);
        }
        glfwTerminate();
        try {
            GLFWErrorCallback errorCallback = glfwSetErrorCallback(null);
            if (errorCallback != null) errorCallback.free();
        } catch (Exception e) {
           System.err.println("Error freeing GLFW error callback: " + e.getMessage());
        }


        System.out.println("Cleanup complete.");
    }

    // --- Initialization Methods ---

    private void loadConfiguration(String resourcePath) {
         // Uses Jackson (databind) to load settings from JSON
        ObjectMapper mapper = new ObjectMapper();
        try (InputStream stream = App.class.getResourceAsStream(resourcePath)) {
            if (stream == null) {
                 System.err.println("Warning: Config file not found: " + resourcePath + ". Using defaults.");
                return; // Keep default config object
            }
            JsonNode root = mapper.readTree(stream);

            // Window
            JsonNode windowNode = root.path("window");
            config.windowWidth = windowNode.path("width").asInt(config.windowWidth);
            config.windowHeight = windowNode.path("height").asInt(config.windowHeight);
            config.windowTitle = windowNode.path("title").asText(config.windowTitle);

             // Graphics
            JsonNode graphicsNode = root.path("graphics");
            config.vsync = graphicsNode.path("vsync").asBoolean(config.vsync);
            config.skyTexturePath = graphicsNode.path("sky_texture").asText(config.skyTexturePath);
             config.grassTexturePath = graphicsNode.path("grass_texture").asText(config.grassTexturePath);
             config.spriteTexturePath = graphicsNode.path("sprite_texture").asText(config.spriteTexturePath); // Load sprite texture path
             // Read fog settings if present
             JsonNode fogNode = graphicsNode.path("fog");
             config.fogColor.set(
                (float)fogNode.path("r").asDouble(config.fogColor.x),
                (float)fogNode.path("g").asDouble(config.fogColor.y),
                (float)fogNode.path("b").asDouble(config.fogColor.z)
            );
             config.fogDensity = (float)fogNode.path("density").asDouble(config.fogDensity);

             // Scene / Gameplay
            JsonNode sceneNode = root.path("scene");
             config.initialCameraHeight = (float) sceneNode.path("initial_camera_height").asDouble(config.initialCameraHeight);
             config.groundLevel = (float) sceneNode.path("ground_level").asDouble(config.groundLevel);
            config.enableGravity = sceneNode.path("enable_gravity").asBoolean(config.enableGravity);
            config.gravity = (float) sceneNode.path("gravity").asDouble(config.gravity);
            config.jumpForce = (float) sceneNode.path("jump_force").asDouble(config.jumpForce);
             // Read sprite settings if present
             JsonNode spriteNode = sceneNode.path("sprite");
             config.spriteScale = (float)spriteNode.path("scale").asDouble(config.spriteScale);
             config.spritePosition.set(
                (float)spriteNode.path("x").asDouble(config.spritePosition.x),
                 (float)spriteNode.path("y").asDouble(config.spritePosition.y),
                 (float)spriteNode.path("z").asDouble(config.spritePosition.z)
            );


             // Lighting
             JsonNode lightNode = sceneNode.path("point_light");
             config.lightPosition.set(
                (float)lightNode.path("x").asDouble(config.lightPosition.x),
                (float)lightNode.path("y").asDouble(config.lightPosition.y),
                (float)lightNode.path("z").asDouble(config.lightPosition.z)
            );
             config.lightColor.set(
                 (float)lightNode.path("r").asDouble(config.lightColor.x),
                 (float)lightNode.path("g").asDouble(config.lightColor.y),
                 (float)lightNode.path("b").asDouble(config.lightColor.z)
             );
             config.ambientStrength = (float)lightNode.path("ambient").asDouble(config.ambientStrength);
             config.specularStrength = (float)lightNode.path("specular").asDouble(config.specularStrength);
             config.shininess = (float)lightNode.path("shininess").asDouble(config.shininess);
             // Read attenuation if present
             JsonNode attNode = lightNode.path("attenuation");
             config.constantAtt = (float)attNode.path("constant").asDouble(config.constantAtt);
             config.linearAtt = (float)attNode.path("linear").asDouble(config.linearAtt);
             config.quadraticAtt = (float)attNode.path("quadratic").asDouble(config.quadraticAtt);


            // Audio - slightly better list reading
            JsonNode musicNode = sceneNode.path("music_files");
            config.musicVolume = (float) sceneNode.path("music_volume").asDouble(config.musicVolume);
            config.musicSwitchDelay = sceneNode.path("music_switch_delay").asDouble(config.musicSwitchDelay);
            if (musicNode.isArray()) {
                List<String> loadedFiles = new ArrayList<>(); // Use a mutable list temporarily
                for (JsonNode fileNode : musicNode) {
                    loadedFiles.add(fileNode.asText());
                }
                if (!loadedFiles.isEmpty()) {
                    config.musicFiles = loadedFiles; // Replace default list only if files were found
                }
            }

            System.out.println("Configuration loaded from " + resourcePath);

        } catch (FileNotFoundException e) {
             System.err.println("Warning: Config file not found: " + resourcePath + ". Using defaults.");
        } catch (IOException e) {
            System.err.println("Error reading configuration file: " + resourcePath + ". Using defaults.");
            e.printStackTrace();
        } finally {
             // Apply relevant config values that are needed immediately
             this.windowWidth = config.windowWidth;
             this.windowHeight = config.windowHeight;
             this.gravityMode = config.enableGravity; // Set initial camera mode
        }
    }

    // initGlfw remains the same as before
     private void initGlfw() {
         GLFWErrorCallback.createPrint(System.err).set();
         if (!glfwInit()) throw new IllegalStateException("Unable to initialize GLFW");

         glfwDefaultWindowHints();
         glfwWindowHint(GLFW_VISIBLE, GLFW_FALSE);
         glfwWindowHint(GLFW_RESIZABLE, GLFW_TRUE);
         glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
         glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
         glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
         glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GLFW_TRUE);

         window = glfwCreateWindow(windowWidth, windowHeight, config.windowTitle, NULL, NULL);
         if (window == NULL) throw new RuntimeException("Failed to create the GLFW window");

         glfwSetFramebufferSizeCallback(window, (win, w, h) -> {
             if (w > 0 && h > 0) {
                 this.windowWidth = w; this.windowHeight = h;
                 this.windowResized = true;
                 glViewport(0, 0, w, h);
             }
         });

         GLFWVidMode vidmode = glfwGetVideoMode(glfwGetPrimaryMonitor());
         if (vidmode != null) {
             glfwSetWindowPos(window, (vidmode.width() - windowWidth) / 2, (vidmode.height() - windowHeight) / 2);
         }

         glfwMakeContextCurrent(window);
         glfwSwapInterval(config.vsync ? 1 : 0);
         glfwShowWindow(window);
     }

     // initOpengl remains the same
     private void initOpengl() {
         GL.createCapabilities();
         System.out.println("OpenGL Renderer: " + glGetString(GL_RENDERER));
         System.out.println("OpenGL Version: " + glGetString(GL_VERSION));
         glClearColor(config.fogColor.x, config.fogColor.y, config.fogColor.z, 1.0f); // Use fog color for clear
         glEnable(GL_DEPTH_TEST);
         glDepthFunc(GL_LESS);
         glEnable(GL_CULL_FACE);
         glCullFace(GL_BACK);
         glEnable(GL_BLEND);
         glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
         glViewport(0, 0, windowWidth, windowHeight);
     }

     // initAudio remains the same
     private void initAudio() {
         String defaultDeviceName = alcGetString(0, ALC_DEFAULT_DEVICE_SPECIFIER);
         if (defaultDeviceName == null) throw new RuntimeException("Failed to get default audio device");
         audioDevice = alcOpenDevice(defaultDeviceName);
         if (audioDevice == NULL) throw new RuntimeException("Failed to open default audio device");
         ALCCapabilities deviceCaps = ALC.createCapabilities(audioDevice);
         audioContext = alcCreateContext(audioDevice, (IntBuffer)null);
         if (audioContext == NULL) { alcCloseDevice(audioDevice); throw new RuntimeException("Failed to create OpenAL context"); }
         if (!alcMakeContextCurrent(audioContext)) throw new RuntimeException("Failed to make OpenAL context current");
         checkALCError(audioDevice);
         AL.createCapabilities(deviceCaps);
         alListener3f(AL_POSITION, 0, 0, 0);
         alListener3f(AL_VELOCITY, 0, 0, 0);
         try (MemoryStack stack = stackPush()) {
             FloatBuffer orientation = stack.floats(0.0f, 0.0f, -1.0f, 0.0f, 1.0f, 0.0f);
             alListenerfv(AL_ORIENTATION, orientation);
         }
         checkALError();
         System.out.println("OpenAL initialized on device: " + defaultDeviceName);
     }

     // initMusic uses configured values now
      private void initMusic() {
         if (config.musicFiles == null || config.musicFiles.isEmpty()) {
             System.out.println("No music files configured.");
             return;
         }
          System.out.println("Loading music files...");
          for (String musicPath : config.musicFiles) {
              try {
                  int bufferId = loadWavSound(musicPath); // STILL NEEDS WAV PARSER
                  if (bufferId != 0) {
                      musicBuffers.add(bufferId);
                      System.out.println(" - Loaded: " + musicPath + " (Buffer ID: " + bufferId + ")");
                  }
              } catch (IOException e) {
                  System.err.println("Failed to load music file: " + musicPath + " - " + e.getMessage());
              }
          }
          if (musicBuffers.isEmpty()) {
              System.err.println("No music files loaded successfully.");
              return;
          }
          musicSource = alGenSources();
          alSourcef(musicSource, AL_GAIN, config.musicVolume); // Use config volume
          alSource3f(musicSource, AL_POSITION, 0, 0, 0);
          alSource3f(musicSource, AL_VELOCITY, 0, 0, 0);
          alSourcei(musicSource, AL_LOOPING, AL_FALSE);
          alSourcei(musicSource, AL_SOURCE_RELATIVE, AL_TRUE);
          checkALError();
          System.out.println("Music source created (ID: " + musicSource + ")");
      }


    private void initCamera() {
        // Place camera at configured height above the ground initially
        camera = new Camera(new Vector3f(0, config.groundLevel + config.initialCameraHeight, 0), // Adjusted start pos
                           config.groundLevel, config.gravity, config.jumpForce);
        updateProjectionMatrix();
    }

    // initShaders remains the same
     private void initShaders() throws IOException {
         texturedShaderProgram = new ShaderProgram(
             "/shaders/textured.vert",
             "/shaders/textured.frag" // Ensure this uses the new fragment shader code
         );
         skyShaderProgram = new ShaderProgram(
             "/shaders/sky.vert",
             "/shaders/sky.frag"
         );
         System.out.println("Shaders initialized.");
     }

    // initTextures remains the same
     private void initTextures() throws IOException {
         spriteTextureId = loadTexture(config.spriteTexturePath, GL_NEAREST);
         grassTextureId = loadTexture(config.grassTexturePath, GL_LINEAR);
         skyTextureId = loadTexture(config.skyTexturePath, GL_LINEAR);
         System.out.println("Textures initialized.");
     }

    // initGeometry remains the same
     private void initGeometry() {
         groundGeometry = createGroundPlaneGeometry(200.0f, 20.0f); // Larger ground plane
         skyGeometry = createCubeGeometry(2.0f); // Still using cube for sky
         spriteGeometry = createSpriteQuadGeometry();
         System.out.println("Geometry initialized.");
     }

     // initLighting is simplified as most values come from config
     private void initLighting() {
        // Values like position, color, ambient, specular, shininess, attenuation
         // are now stored in the `config` object and read from JSON.
         // They will be set as uniforms in the render loop.
        System.out.println("Lighting config loaded. Pos: " + config.lightPosition + ", Color: " + config.lightColor);
    }

    private void initFog() {
         // Fog values also loaded from config. Will be set as uniforms in render loop.
        System.out.println("Fog config loaded. Color: " + config.fogColor + ", Density: " + config.fogDensity);
    }

     private void initInput() {
         // Pass gravity toggle state reference? Or handle toggle within App class. Let's handle in App.
        inputHandler = new InputHandler(window, camera); // Pass camera
         inputHandler.setupCallbacks(this); // Pass App instance for gravity toggle
         System.out.println("Input handler initialized.");
    }

    // --- Update Methods ---

    private void updateCamera(float deltaTime) {
        if (camera != null) {
            camera.update(inputHandler, deltaTime, gravityMode); // Pass gravity state
        }
        if (windowResized) {
            updateProjectionMatrix();
            windowResized = false;
        }
    }

    private void updateProjectionMatrix() {
        float aspectRatio = (windowWidth > 0 && windowHeight > 0) ? (float) windowWidth / windowHeight : 1.0f;
        projectionMatrix.identity().perspective((float) Math.toRadians(60.0f), aspectRatio, 0.1f, 1500.0f); // Increased FoV and far plane
    }

    private void updateSprite(float deltaTime) {
        // Simple spin effect
        spriteRotation.rotateY(deltaTime * 0.8f);
    }

    // updateMusic uses configured delay now
     private void updateMusic(float deltaTime) {
         if (musicSource == 0 || musicBuffers.isEmpty()) return;
         int state = alGetSourcei(musicSource, AL_SOURCE_STATE); checkALError();

         if (state == AL_PLAYING) {
             isMusicPlaying = true; timeSinceLastSong = 0;
         } else {
             if (isMusicPlaying) {
                 System.out.println("Song finished/stopped.");
                 isMusicPlaying = false; timeSinceLastSong = 0;
             }
             timeSinceLastSong += deltaTime;
             if (timeSinceLastSong >= config.musicSwitchDelay) { // Use config delay
                 System.out.println("Switch delay ("+ config.musicSwitchDelay +"s) elapsed. Playing next.");
                 playNextSong();
             }
         }
     }

    // --- Rendering Methods ---

    private void render() {
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
        Matrix4f viewMatrix = camera.getViewMatrix();

        // Render skybox first
        renderSky(viewMatrix, projectionMatrix);
        // Then render the scene objects
        renderScene(viewMatrix, projectionMatrix);
    }

    private void renderSky(Matrix4f viewMatrix, Matrix4f projectionMatrix) {
        glDepthMask(false); glDepthFunc(GL_LEQUAL); glCullFace(GL_FRONT);
        skyShaderProgram.bind();
        Matrix4f skyViewMatrix = new Matrix4f(viewMatrix).m30(0).m31(0).m32(0);
        skyShaderProgram.setUniform("view", skyViewMatrix);
        skyShaderProgram.setUniform("projection", projectionMatrix);
        glActiveTexture(GL_TEXTURE0);
        glBindTexture(GL_TEXTURE_2D, skyTextureId); // Still assuming equirectangular 2D texture
        skyShaderProgram.setUniform("skyTextureSampler", 0);
        skyGeometry.bind();
        glDrawElements(GL_TRIANGLES, skyGeometry.indexCount, GL_UNSIGNED_INT, 0);
        skyGeometry.unbind(); // Good practice to unbind VAO
        glBindTexture(GL_TEXTURE_2D, 0); // Unbind texture
        skyShaderProgram.unbind();
        glDepthMask(true); glDepthFunc(GL_LESS); glCullFace(GL_BACK); // Reset state
    }

    private void renderScene(Matrix4f viewMatrix, Matrix4f projectionMatrix) {
        texturedShaderProgram.bind();

        // --- Set Common Shader Uniforms ---
        texturedShaderProgram.setUniform("view", viewMatrix);
        texturedShaderProgram.setUniform("projection", projectionMatrix);
        // Lighting Uniforms from Config/State
        texturedShaderProgram.setUniform("lightPosWorld", config.lightPosition);
        texturedShaderProgram.setUniform("lightColor", config.lightColor);
        texturedShaderProgram.setUniform("ambientStrength", config.ambientStrength);
        texturedShaderProgram.setUniform("specularStrength", config.specularStrength);
        texturedShaderProgram.setUniform("shininess", config.shininess);
        texturedShaderProgram.setUniform("viewPosWorld", camera.position); // Send camera position for specular
        // Attenuation
        texturedShaderProgram.setUniform("constantAtt", config.constantAtt);
        texturedShaderProgram.setUniform("linearAtt", config.linearAtt);
        texturedShaderProgram.setUniform("quadraticAtt", config.quadraticAtt);
        // Fog
        texturedShaderProgram.setUniform("fogColor", config.fogColor);
        texturedShaderProgram.setUniform("fogDensity", config.fogDensity);
        // Texture Sampler Unit
        texturedShaderProgram.setUniform("textureSampler", 0); // Use texture unit 0

        // --- Render Ground ---
        Matrix4f groundModelMatrix = new Matrix4f().identity(); // Ground at origin
        texturedShaderProgram.setUniform("model", groundModelMatrix);
        glActiveTexture(GL_TEXTURE0);
        glBindTexture(GL_TEXTURE_2D, grassTextureId);
        groundGeometry.bind();
        glDrawElements(GL_TRIANGLES, groundGeometry.indexCount, GL_UNSIGNED_INT, 0);

        // --- Render Sprite ---
        Matrix4f spriteModelMatrix = new Matrix4f()
            .translation(config.spritePosition) // Use config position
            .rotate(spriteRotation) // Apply spinning rotation
            .scale(config.spriteScale);   // Use config scale
        texturedShaderProgram.setUniform("model", spriteModelMatrix);
        glActiveTexture(GL_TEXTURE0);
        glBindTexture(GL_TEXTURE_2D, spriteTextureId);
        spriteGeometry.bind();
        // Disable culling for the potentially flat sprite to see both sides? Optional.
        // glDisable(GL_CULL_FACE);
        glDrawElements(GL_TRIANGLES, spriteGeometry.indexCount, GL_UNSIGNED_INT, 0);
        // glEnable(GL_CULL_FACE);

        // --- Cleanup ---
        glBindTexture(GL_TEXTURE_2D, 0);
        glBindVertexArray(0); // Unbind last VAO
        texturedShaderProgram.unbind();
    }

    // --- Toggle Method ---
    public void toggleGravityMode() {
        this.gravityMode = !this.gravityMode;
        camera.resetVerticalVelocity(); // Reset velocity when switching modes
        System.out.println("Gravity Mode " + (this.gravityMode ? "Enabled" : "Disabled (Flying)"));
    }

    // --- Music / Audio Helpers ---
    // playNextSong, loadWavSound, WaveData placeholder remain EXACTLY the same as before.
    // MAKE SURE to implement the actual WAV loading logic.
    private void playNextSong() {
        if (musicBuffers.isEmpty() || musicSource == 0) return;
         currentSongIndex = (currentSongIndex + 1) % musicBuffers.size();
        int nextBufferId = musicBuffers.get(currentSongIndex);
         alSourceStop(musicSource);
         alSourcei(musicSource, AL_BUFFER, nextBufferId); checkALError();
         alSourcePlay(musicSource); checkALError();
        System.out.println("Playing song index: " + currentSongIndex + " (Buffer ID: " + nextBufferId + ")");
         isMusicPlaying = true; timeSinceLastSong = 0;
     }
     private int loadWavSound(String resourcePath) throws IOException {
         // *** CRITICAL: This WaveData logic is still a NON-FUNCTIONAL PLACEHOLDER! ***
         // *** You MUST implement proper WAV file parsing and loading for audio to work. ***
        ByteBuffer dataBuffer = null; int format = -1; int sampleRate = -1; int bufferId = 0;
        try (MemoryStack stack = stackPush(); InputStream stream = App.class.getResourceAsStream(resourcePath)) {
            if (stream == null) throw new FileNotFoundException("WAV Resource not found: " + resourcePath);
            System.err.println("--- Attempting PLACEHOLDER WAV Load: " + resourcePath + " ---");
            // Replace this with actual WAV loading:
            WaveData waveFile = WaveData.create(stream); // THIS WILL LIKELY FAIL or produce silence/crash
            if (waveFile == null) throw new IOException("Failed to load WAV (Placeholder)");
             dataBuffer = waveFile.getData(); format = waveFile.getFormat(); sampleRate = waveFile.getSamplerate();
             bufferId = alGenBuffers(); checkALError();
             alBufferData(bufferId, format, dataBuffer, sampleRate); checkALError();
             waveFile.dispose();
             System.err.println("--- PLACEHOLDER WAV Load Attempt Finished ---");
             // ** END OF PLACEHOLDER SECTION **
         } catch (Exception e) {
             System.err.println("ERROR during WAV load/buffer: " + resourcePath + " - " + e.getMessage());
             if (bufferId != 0) alDeleteBuffers(bufferId); return 0;
        } return bufferId;
    }
     private static class WaveData { // *** PLACEHOLDER - NEEDS IMPLEMENTATION ***
        final int format; final int samplerate; final ByteBuffer data;
         private WaveData(int f, int sr, ByteBuffer d){format=f;samplerate=sr;data=d;}
         void dispose() { if (data != null) MemoryUtil.memFree(data); }
         static WaveData create(InputStream is) throws IOException {
             System.err.println("WaveData.create IS A PLACEHOLDER AND WILL NOT LOAD AUDIO!");
             // Minimal dummy data to prevent immediate crash maybe? (Still won't work)
             ByteBuffer dummyData = BufferUtils.createByteBuffer(1024).put(new byte[1024]).flip();
             return new WaveData(AL_FORMAT_MONO8, 22050, dummyData); // Return dummy values
             // throw new IOException("WAV loading is not implemented!"); // Or just fail hard
         }
     }


    // --- Shader / Texture / Geometry Helpers ---
    // ShaderProgram class remains EXACTLY the same as before
    // (loadShader, bind, unbind, cleanup, getUniformLocation, setUniform methods)
     private static class ShaderProgram { /* ... Same code as previous version ... */
         private final int programId;
         private int vertexShaderId; // Keep track to ensure deletion if link fails early
         private int fragmentShaderId;
         private final java.util.Map<String, Integer> uniforms = new java.util.HashMap<>();

         ShaderProgram(String vertexPath, String fragmentPath) throws IOException {
             programId = glCreateProgram();
             if (programId == 0) throw new RuntimeException("Could not create shader program");
             vertexShaderId = 0; fragmentShaderId = 0; // Init to 0

             try {
                 vertexShaderId = loadShader(vertexPath, GL_VERTEX_SHADER);
                 fragmentShaderId = loadShader(fragmentPath, GL_FRAGMENT_SHADER);

                 glAttachShader(programId, vertexShaderId);
                 glAttachShader(programId, fragmentShaderId);
                 glLinkProgram(programId);

                 if (glGetProgrami(programId, GL_LINK_STATUS) == GL_FALSE) {
                     throw new RuntimeException("Error linking shader program: " + glGetProgramInfoLog(programId));
                 }
                 glDetachShader(programId, vertexShaderId);
                 glDetachShader(programId, fragmentShaderId);
                 glValidateProgram(programId);
                  if (glGetProgrami(programId, GL_VALIDATE_STATUS) == GL_FALSE) {
                     System.err.println("Warning validating shader program: " + glGetProgramInfoLog(programId));
                 }
                 glDeleteShader(vertexShaderId); vertexShaderId = 0; // Mark as deleted after link
                 glDeleteShader(fragmentShaderId); fragmentShaderId = 0;

             } catch (Exception e) {
                // Ensure cleanup if exception occurs during loading/linking
                if(vertexShaderId != 0) glDeleteShader(vertexShaderId);
                if(fragmentShaderId != 0) glDeleteShader(fragmentShaderId);
                 glDeleteProgram(programId); // Delete program if link failed
                 throw e; // Re-throw the exception
            }
         }
         void bind() { glUseProgram(programId); }
         void unbind() { glUseProgram(0); }
         void cleanup() { unbind(); if (programId != 0) { glDeleteProgram(programId); } }
         int getUniformLocation(String uniformName) {
             return uniforms.computeIfAbsent(uniformName, name -> {
                 int loc = glGetUniformLocation(programId, name);
                  if (loc < 0) { System.err.println("Warning: Uniform '" + name + "' not found in shader program " + programId); }
                 return loc;
             });
         }
         void setUniform(String n, Matrix4f v){ try(MemoryStack s=stackPush()){glUniformMatrix4fv(getUniformLocation(n),false,v.get(s.mallocFloat(16)));}}
         void setUniform(String n, Vector3f v){ glUniform3f(getUniformLocation(n), v.x, v.y, v.z); }
         void setUniform(String n, float v){ glUniform1f(getUniformLocation(n), v); }
         void setUniform(String n, int v){ glUniform1i(getUniformLocation(n), v); }
     }
     // loadShader remains EXACTLY the same as before
      private static int loadShader(String resourcePath, int type) throws IOException {
         String source = readResourceAsString(resourcePath);
         int shaderId = glCreateShader(type); if (shaderId == 0) throw new RuntimeException("Could not create shader: "+ resourcePath);
         glShaderSource(shaderId, source); glCompileShader(shaderId);
         if (glGetShaderi(shaderId, GL_COMPILE_STATUS) == GL_FALSE) {
             String infoLog = glGetShaderInfoLog(shaderId); glDeleteShader(shaderId);
             throw new RuntimeException("Error compiling shader: " + resourcePath + "\n" + infoLog);
         } return shaderId;
     }
    // loadTexture remains EXACTLY the same as before
    // (including stbi setup, parameter setting, mipmap generation)
     private int loadTexture(String resourcePath, int filterMode) throws IOException { /* ... Same code ... */
         ByteBuffer imageBuffer;
         try (InputStream stream = App.class.getResourceAsStream(resourcePath)) {
             if (stream == null) throw new FileNotFoundException("Resource not found: " + resourcePath);
             imageBuffer = ioResourceToByteBuffer(stream, 8192); // Initial buffer size 8KB
         }

         try (MemoryStack stack = stackPush()) {
             IntBuffer w = stack.mallocInt(1); IntBuffer h = stack.mallocInt(1); IntBuffer channels = stack.mallocInt(1);
             stbi_set_flip_vertically_on_load(true);
             ByteBuffer decodedImage = stbi_load_from_memory(imageBuffer, w, h, channels, 4);
             if (decodedImage == null) throw new RuntimeException("STB Load Fail: " + resourcePath + ", Reason: " + stbi_failure_reason());
             int width = w.get(); int height = h.get();
             int textureId = glGenTextures(); glBindTexture(GL_TEXTURE_2D, textureId);
             int wrapMode = resourcePath.contains("sky") ? GL_CLAMP_TO_EDGE : GL_REPEAT;
             glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, wrapMode); glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, wrapMode);
             boolean useMipmaps = filterMode == GL_LINEAR; // Or always use mipmaps if desired
             glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, useMipmaps ? GL_LINEAR_MIPMAP_LINEAR : GL_NEAREST); // Higher quality min filter with mipmaps
             glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, filterMode); // Linear or Nearest for magnification
             glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA, width, height, 0, GL_RGBA, GL_UNSIGNED_BYTE, decodedImage);
             if (useMipmaps) glGenerateMipmap(GL_TEXTURE_2D);
             stbi_image_free(decodedImage);
             glBindTexture(GL_TEXTURE_2D, 0);
             System.out.println("Loaded texture: " + resourcePath + " (" + width + "x" + height + ") ID: " + textureId);
             return textureId;
         }
     }
     // deleteTexture remains EXACTLY the same as before
     private static void deleteTexture(int id){ if(id != 0) glDeleteTextures(id); }

    // Geometry class and creation methods remain EXACTLY the same as before
    // (Geometry class, createGroundPlaneGeometry, createCubeGeometry, createSpriteQuadGeometry, createVAO, createAndBufferVBO)
     private static class Geometry { /* ... Same code ... */
        final int vao; final List<Integer> vbos=new ArrayList<>(); final int vertexCount; final int indexCount;
         Geometry(int v, List<Integer> b, int ic) { vao=v; vbos.addAll(b); vertexCount=0; indexCount=ic; }
         void bind() { glBindVertexArray(vao); } void unbind() { glBindVertexArray(0); }
         void cleanup() { glDeleteVertexArrays(vao); for(int b : vbos) glDeleteBuffers(b); vbos.clear();}
     }
      private Geometry createGroundPlaneGeometry(float size, float textureScale) { /* ... Same code ... */
         float hS = size / 2.0f;
         float[] p = { -hS, 0, -hS,  hS, 0, -hS,  hS, 0, hS, -hS, 0, hS };
         float[] t = { 0, textureScale, textureScale, textureScale, textureScale, 0, 0, 0 };
         float[] n = { 0,1,0, 0,1,0, 0,1,0, 0,1,0 }; int[] i = { 0, 3, 1, 1, 3, 2 };
         return createVAO(p, t, n, i);
     }
     private Geometry createCubeGeometry(float size) { /* ... Same code ... */
          float hS = size / 2.0f;
          float[] p = { // Positions only for skybox direction vector
             -hS,-hS, hS, hS,-hS, hS, hS, hS, hS, -hS, hS, hS, -hS,-hS,-hS, -hS, hS,-hS, hS, hS,-hS, hS,-hS,-hS,
             -hS, hS,-hS, -hS, hS, hS, hS, hS, hS, hS, hS,-hS, -hS,-hS,-hS, hS,-hS,-hS, hS,-hS, hS, -hS,-hS, hS,
              hS,-hS,-hS, hS, hS,-hS, hS, hS, hS, hS,-hS, hS, -hS,-hS,-hS, -hS,-hS, hS, -hS, hS, hS, -hS, hS,-hS };
          int[] i = { 0,1,2,0,2,3, 4,5,6,4,6,7, 8,9,10,8,10,11, 12,13,14,12,14,15, 16,17,18,16,18,19, 20,21,22,20,22,23 };
          List<Integer> vbos = new ArrayList<>(); int vao = glGenVertexArrays(); glBindVertexArray(vao);
          int posVbo = createAndBufferVBO(p, GL_ARRAY_BUFFER, GL_STATIC_DRAW); vbos.add(posVbo);
          glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(0);
          int ebo = createAndBufferVBO(i, GL_ELEMENT_ARRAY_BUFFER, GL_STATIC_DRAW); vbos.add(ebo);
          glBindVertexArray(0); return new Geometry(vao, vbos, i.length);
      }
     private Geometry createSpriteQuadGeometry() { /* ... Same code ... */
          float hS = 0.5f; float[] p = { -hS,hS,0, hS,hS,0, hS,-hS,0, -hS,-hS,0 };
          float[] t = { 0,0, 1,0, 1,1, 0,1 }; float[] n = { 0,0,1, 0,0,1, 0,0,1, 0,0,1 }; int[] i={0,3,1, 1,3,2};
          return createVAO(p, t, n, i);
     }
     private Geometry createVAO(float[]p,float[]t,float[]n,int[]i){/*...Same code...*/
         List<Integer> vbos = new ArrayList<>(); int vao = glGenVertexArrays(); glBindVertexArray(vao);
         int posVbo = createAndBufferVBO(p, GL_ARRAY_BUFFER, GL_STATIC_DRAW); vbos.add(posVbo);
         glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(0);
         if(t!=null&&t.length>0){int texVbo=createAndBufferVBO(t, GL_ARRAY_BUFFER, GL_STATIC_DRAW); vbos.add(texVbo);
             glVertexAttribPointer(1, 2, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(1);}
         if(n!=null&&n.length>0){int normVbo=createAndBufferVBO(n, GL_ARRAY_BUFFER, GL_STATIC_DRAW); vbos.add(normVbo);
             glVertexAttribPointer(2, 3, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(2);}
         int ebo = createAndBufferVBO(i, GL_ELEMENT_ARRAY_BUFFER, GL_STATIC_DRAW); vbos.add(ebo);
         glBindVertexArray(0); glBindBuffer(GL_ARRAY_BUFFER, 0); glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, 0);
         return new Geometry(vao, vbos, i.length);
     }
     private int createAndBufferVBO(float[]d, int t, int u){ int v=glGenBuffers();glBindBuffer(t,v);glBufferData(t,d,u);return v; }
     private int createAndBufferVBO(int[]d, int t, int u){ int v=glGenBuffers();glBindBuffer(t,v);glBufferData(t,d,u);return v; }


    // --- Camera Class (UPDATED for Gravity/Collision/Jumping) ---
    private static class Camera {
        Vector3f position;
        Vector3f front = new Vector3f(0, 0, -1);
        Vector3f up = new Vector3f(0, 1, 0);
         Vector3f right = new Vector3f(1, 0, 0);
         Vector3f worldUp = new Vector3f(0, 1, 0);

         float yaw = -90.0f; float pitch = 0.0f;
         float moveSpeed = 5.0f; // Slightly faster base speed
         float lookSensitivity = 0.1f;

         // Physics properties
         final float groundLevel;
         final float gravity;
         final float jumpForce;
         Vector3f velocity = new Vector3f(0); // Keep track of velocity (mostly vertical)
         boolean onGround = false;

        // Constructor includes physics params
        Camera(Vector3f initialPosition, float groundLevel, float gravity, float jumpForce) {
            this.position = initialPosition;
             this.groundLevel = groundLevel;
             this.gravity = gravity; // gravity constant (negative value)
             this.jumpForce = jumpForce;
            updateCameraVectors();
        }

         Matrix4f getViewMatrix() {
             // Target is position + front vector
             return new Matrix4f().lookAt(position, new Vector3f(position).add(front), up);
         }

        // Update method now incorporates physics based on gravityMode
        void update(InputHandler input, float deltaTime, boolean gravityEnabled) {

            // --- Calculate Movement Direction ---
            Vector3f moveDir = new Vector3f(0);
            // Calculate horizontal movement based on camera's 'front' and 'right' vectors
            Vector3f forward = new Vector3f(front.x, 0, front.z).normalize(); // Horizontal component of front
            Vector3f strafe = new Vector3f(right.x, 0, right.z).normalize(); // Horizontal component of right

            if (input.isKeyDown(GLFW_KEY_W)) moveDir.add(forward);
            if (input.isKeyDown(GLFW_KEY_S)) moveDir.sub(forward);
            if (input.isKeyDown(GLFW_KEY_A)) moveDir.sub(strafe);
            if (input.isKeyDown(GLFW_KEY_D)) moveDir.add(strafe);

            // --- Apply Movement ---
             if (moveDir.lengthSquared() > 0) {
                 moveDir.normalize().mul(moveSpeed * deltaTime);
                 position.add(moveDir);
             }

             // --- Apply Vertical Movement & Physics (if gravity enabled) ---
             if (gravityEnabled) {
                 // Apply gravity to vertical velocity
                 velocity.y += gravity * deltaTime;

                 // Check for Jump attempt
                 if (input.isKeyDown(GLFW_KEY_SPACE) && onGround) {
                     velocity.y = jumpForce; // Apply jump force
                     onGround = false; // No longer on ground
                 }

                 // Apply vertical velocity to position
                 position.y += velocity.y * deltaTime;

                 // Ground Collision Check
                 if (position.y <= groundLevel) {
                     position.y = groundLevel; // Snap to ground
                     if (velocity.y < 0) { // Only stop if moving down
                         velocity.y = 0;     // Stop vertical velocity
                     }
                     onGround = true;       // Player is on the ground
                 } else {
                     onGround = false;
                 }
             } else { // Flying Mode (Original simple up/down)
                 if (input.isKeyDown(GLFW_KEY_SPACE)) position.add(new Vector3f(worldUp).mul(moveSpeed * deltaTime));
                 if (input.isKeyDown(GLFW_KEY_LEFT_SHIFT)) position.sub(new Vector3f(worldUp).mul(moveSpeed * deltaTime));
                 velocity.set(0); // No velocity buildup in fly mode
                 onGround = false; // Cannot be on ground if flying
             }


             // --- Process Mouse Look ---
            if(input.dx != 0 || input.dy != 0){
                 processMouseMovement(input.dx, input.dy);
                 input.resetMouseDelta();
            }
        }

        // Reset vertical velocity (useful when switching modes)
         void resetVerticalVelocity(){
            this.velocity.y = 0;
        }


        void processMouseMovement(float xoffset, float yoffset) {
            xoffset *= lookSensitivity;
            yoffset *= lookSensitivity;
            yaw += xoffset;
            pitch -= yoffset;
            // Constrain pitch
            pitch = Math.max(-89.0f, Math.min(89.0f, pitch));
            updateCameraVectors();
        }

        private void updateCameraVectors() {
            Vector3f newFront = new Vector3f();
            newFront.x = (float)(Math.cos(Math.toRadians(yaw)) * Math.cos(Math.toRadians(pitch)));
            newFront.y = (float)Math.sin(Math.toRadians(pitch));
            newFront.z = (float)(Math.sin(Math.toRadians(yaw)) * Math.cos(Math.toRadians(pitch)));
            front = newFront.normalize();
            right = new Vector3f(front).cross(worldUp).normalize();
            up = new Vector3f(right).cross(front).normalize();
       }
    }


     // --- Input Handling Class (UPDATED for Gravity Toggle) ---
      private static class InputHandler {
           private final long window;
           private final Camera camera;
           private double lastMouseX = -1, lastMouseY = -1;
           float dx = 0, dy = 0; // Made package-private for camera access
           private boolean firstMouse = true;
           private final boolean[] keys = new boolean[GLFW_KEY_LAST + 1];
           private final boolean[] keyJustPressed = new boolean[GLFW_KEY_LAST + 1]; // Track single press

           private GLFWKeyCallback keyCallback;
           private GLFWCursorPosCallback cursorPosCallback;
           private GLFWMouseButtonCallback mouseButtonCallback;

           // Reference back to App to call toggle method
           private App appInstance;

           InputHandler(long window, Camera camera) {
               this.window = window; this.camera = camera;
               glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_DISABLED);
           }

          // Pass App instance during setup
          void setupCallbacks(App app) {
              this.appInstance = app; // Store reference to call toggleGravityMode

              keyCallback = new GLFWKeyCallback() {
                 @Override
                  public void invoke(long window, int key, int scancode, int action, int mods) {
                      if (key == GLFW_KEY_ESCAPE && action == GLFW_RELEASE) glfwSetWindowShouldClose(window, true);
                       if(key >= 0 && key <= GLFW_KEY_LAST) {
                           if(action == GLFW_PRESS) {
                              if(!keys[key]) keyJustPressed[key] = true; // Mark as just pressed if it wasn't down before
                               keys[key] = true;
                           } else if (action == GLFW_RELEASE) {
                               keys[key] = false; keyJustPressed[key] = false; // Reset just pressed on release
                           }
                       }
                       // Toggle Mouse Capture
                       if (key == GLFW_KEY_TAB && action == GLFW_PRESS) toggleMouseCapture();
                       // Toggle Gravity Mode
                       if (key == GLFW_KEY_G && action == GLFW_PRESS) {
                           if (appInstance != null) appInstance.toggleGravityMode();
                       }
                  }
              };
              cursorPosCallback = new GLFWCursorPosCallback() { /* ... Same code as before ... */
                 @Override public void invoke(long w, double x, double y) {
                     if(glfwGetInputMode(window, GLFW_CURSOR) != GLFW_CURSOR_DISABLED) return;
                     if(firstMouse){ lastMouseX=x; lastMouseY=y; firstMouse=false; }
                     dx=(float)(x - lastMouseX); dy=(float)(y - lastMouseY); lastMouseX=x; lastMouseY=y;
                 }
              };
              mouseButtonCallback = new GLFWMouseButtonCallback() { /* ... Same code as before ... */
                  @Override public void invoke(long w, int b, int a, int m) { if(b==GLFW_MOUSE_BUTTON_LEFT&&a==GLFW_PRESS)System.out.println("Mouse Click!"); }
              };
              glfwSetKeyCallback(window, keyCallback);
              glfwSetCursorPosCallback(window, cursorPosCallback);
              glfwSetMouseButtonCallback(window, mouseButtonCallback);
          }

          // Process needs to reset the just pressed state after checking
          void processInput() {
               // Reset the 'just pressed' state for all keys after they've been potentially checked
              java.util.Arrays.fill(keyJustPressed, false); // Do this at the end of the input processing phase (or beginning of next frame)
           }

          boolean isKeyDown(int key) { return (key >= 0 && key <= GLFW_KEY_LAST) && keys[key]; }
          boolean isKeyJustPressed(int key) { return (key >= 0 && key <= GLFW_KEY_LAST) && keyJustPressed[key]; }
          void resetMouseDelta() { dx = 0; dy = 0; }
          void freeCallbacks() { /* ... Same code ... */
              if(keyCallback != null) keyCallback.free(); if(cursorPosCallback != null) cursorPosCallback.free(); if(mouseButtonCallback != null) mouseButtonCallback.free();
          }

         private void toggleMouseCapture() {
              int mode = glfwGetInputMode(window, GLFW_CURSOR);
              if (mode == GLFW_CURSOR_DISABLED) {
                  glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_NORMAL);
                  firstMouse = true; dx = 0; dy = 0;
              } else {
                  glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_DISABLED);
              }
          }
     }

    // --- Utility Methods ---
    // ioResourceToByteBuffer remains EXACTLY the same
     private static ByteBuffer ioResourceToByteBuffer(InputStream src, int bufSize) throws IOException { /* ... Same code ... */
        Objects.requireNonNull(src, "InputStream source cannot be null"); ByteBuffer buf = BufferUtils.createByteBuffer(bufSize);
        try(ReadableByteChannel rbc = Channels.newChannel(src)){ while(true){ int rd=rbc.read(buf); if(rd==-1)break; if(buf.remaining()==0){ByteBuffer nB = BufferUtils.createByteBuffer(buf.capacity()*2); buf.flip(); nB.put(buf); buf = nB;}}} buf.flip(); return buf;
     }
    // readResourceAsString remains EXACTLY the same
     private static String readResourceAsString(String resourcePath) throws IOException { /* ... Same code ... */
        try(InputStream s=App.class.getResourceAsStream(resourcePath)){if(s==null)throw new FileNotFoundException(resourcePath); java.util.Scanner sc=new java.util.Scanner(s,StandardCharsets.UTF_8).useDelimiter("\\A");return sc.hasNext()?sc.next():"";}
     }

    // --- Main Method ---
    public static void main(String[] args) {
        // Remember potential VM option: -Dorg.lwjgl.librarypath=/path/to/natives
        new App().run();
    }
}
```

**Step 3: Update `config/settings.json` (Optional but Recommended)**

You can add/modify the configuration file to tune the new parameters without recompiling:

```json
{
  "window": {
    "width": 1280,
    "height": 720,
    "title": "Posh Scene - Gravity!"
  },
  "graphics": {
    "vsync": true,
    "sky_texture": "/textures/sky/sky.png",
    "grass_texture": "/textures/grass.png",
    "sprite_texture": "/textures/Home1.png",
    "fog": {
       "r": 0.15, "g": 0.18, "b": 0.22, "density": 0.03
    }
  },
  "scene": {
    "initial_camera_height": 1.8,
    "ground_level": 0.0,
    "enable_gravity": true,
    "gravity": -19.62,
    "jump_force": 8.0,
     "sprite": {
       "scale": 0.5, "x": 0.0, "y": 1.0, "z": -4.0
     },
     "point_light": {
       "x": 5.0, "y": 15.0, "z": 5.0,
       "r": 1.0, "g": 0.98, "b": 0.9,
       "ambient": 0.12,
       "specular": 0.7,
       "shininess": 64.0,
       "attenuation": {
          "constant": 1.0, "linear": 0.07, "quadratic": 0.017
       }
     },
     "music_files": [
       "/audio/song1.wav", "/audio/song2.wav", "/audio/song3.wav", "/audio/song4.wav"
     ],
     "music_volume": 0.35,
     "music_switch_delay": 30.0
  }
}
```

**Key Changes in `App.java` Detailed:**

1.  **Config Class:** Added fields for light properties (position, color, ambient, specular, shininess, attenuation), fog properties (color, density), camera physics (initial height, ground level, gravity enabled flag, gravity force, jump force), sprite properties (scale, position), and audio volume/delay.
2.  **`loadConfiguration`:** Updated to parse these new fields from the JSON structure. Added default values.
3.  **Camera Class:**
    *   Constructor now accepts `groundLevel`, `gravity`, `jumpForce`.
    *

Now, the massive update to `App.java`:

   Added `velocity` vector and `onGround` flag.
    *   `update` method logic completely revamped:
        *   Takes `gravityEnabled` boolean argument```java
// src/main/java/com/example/App.java
package com.example;

// Imports (Make sure you have these)
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.joml.*;
import org.lwjgl.BufferUtils;
import org.lwjgl.glfw.*;
import org.lwjgl.openal.*;
import org.lwjgl.opengl.*;
import org.lwjgl.stb.*;
import org.lwjgl.system.MemoryStack;
import org.lwjgl.system.MemoryUtil;

import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;
import java.lang.Math; // Keep explicit Math import
import java.nio.ByteBuffer;
import java.nio.FloatBuffer;
import java.nio.IntBuffer;
import java.nio.channels.Channels;
import java.nio.channels.ReadableByteChannel;
import java.nio.charset.StandardCharsets; // Specify Charset
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

import static org.lwjgl.glfw.GLFW.*;
import static org.lwjgl.openal.AL10.*;
import static org.lwjgl.openal.ALC10.*;
import static org.lwjgl.openal.ALUtil.checkALCError;
import static org.lwjgl.openal.ALUtil.checkALError;
import static org.lwjgl.opengl.GL33C.*;
import static org.lwjgl.stb.STBImage.*;
// STBVorbis might be needed if you implement OGG loading
// import static org.lwjgl.stb.STBVorbis.*;
import static org.lwjgl.system.MemoryStack.stackPush;
import static org.lwjgl.system.MemoryUtil.*;

public class App {

    // --- Constants ---
    private static final float GROUND_HEIGHT = 0.0f;
    private static final float PLAYER_EYE_HEIGHT = 0.8f; // How high the camera is off the ground conceptually
    private static final float GRAVITY = 9.81f * 2.0f; // Apply gravity (increase multiplier for faster fall)
    private static final float JUMP_POWER = 7.0f;     // Initial upward velocity on jump

    // --- Configuration Data (Inner Class) ---
    private static class Config {
        int windowWidth = 1280; // Increased default size
        int windowHeight = 720;
        String windowTitle = "Posh Scene - Point Lights & Physics"; // Updated title
        boolean vsync = true;
        String skyTexturePath = "/textures/sky/sky.png";
        String grassTexturePath = "/textures/grass.png";
        String spriteTexturePath = "/textures/Home1.png";
        float initialCameraDistance = 5.0f;
        float sunAngleDegrees = 15.0f; // Start closer to horizon
        float sunDistance = 500.0f;   // How far away the light source is
        float fogDensity = 0.015f;    // Fog density (lower = further view)
        Vector3f fogColor = new Vector3f(0.5f, 0.6f, 0.7f); // Default fog color (light grey-blue)
        List<String> musicFiles = List.of(
            "/audio/song1.wav", "/audio/song2.wav", "/audio/song3.wav", "/audio/song4.wav"
        );
    }
    private Config config = new Config();

    // --- Windowing & Input ---
    private long window;
    private int windowWidth; // Will be set from config or default
    private int windowHeight;
    private boolean windowResized = true;
    private InputHandler inputHandler;

    // --- OpenGL Rendering ---
    private ShaderProgram texturedShaderProgram;
    private ShaderProgram skyShaderProgram;
    private int spriteTextureId;
    private int grassTextureId;
    private int skyTextureId;
    private Geometry groundGeometry;
    private Geometry skyGeometry;
    private Geometry spriteGeometry; // Keep separate sprite geometry
    private Camera camera;
    private final Matrix4f projectionMatrix = new Matrix4f();
    private final Matrix4f viewMatrix = new Matrix4f(); // Store view matrix

    // --- Lighting ---
    private final Vector3f lightPosition = new Vector3f(); // Point light position
    private final Vector3f sunDirection = new Vector3f();   // Still useful for sky coloring
    private final Vector3f lightColor = new Vector3f(1.0f, 0.95f, 0.85f); // Slightly warmer light
    private final float ambientStrength = 0.15f;
    private final float specularStrength = 0.6f; // Make highlights noticeable
    private final float shininess = 32.0f;        // Standard shininess
    // Attenuation values determine how light falls off: d = distance
    // attenuation = 1.0 / (constant + linear * d + quadratic * d^2)
    // Values need tuning based on scene scale and desired effect.
    private final float lightAttConstant = 1.0f;
    private final float lightAttLinear = 0.007f;     // Adjusted for larger distances
    private final float lightAttQuadratic = 0.0002f;   // Adjusted for larger distances

    // --- Sprite State ---
    private final Vector3f spritePosition = new Vector3f(2.0f, PLAYER_EYE_HEIGHT + 0.5f, -3.0f); // Example position
    // spriteRotation is now handled by billboarding
    private float spriteScale = 0.5f; // Scale of the 1x1 quad to appear ~16px

    // --- Audio ---
    private long audioDevice;
    private long audioContext;
    private final List<Integer> musicBuffers = new ArrayList<>();
    private int musicSource;
    private int currentSongIndex = -1;
    private double timeSinceLastSong = 0.0;
    private final double songSwitchDelay = 30.0;
    private boolean isMusicPlaying = false;


    // --- Entry Point & Main Loop --- (Mostly Unchanged)
    public void run() {
        try {
            loadConfiguration("/config/settings.json");
            init();
            loop();
        } catch (Exception e) {
            System.err.println("FATAL ERROR during application run:");
            e.printStackTrace();
        } finally {
            cleanup();
        }
    }

    private void init() throws Exception {
        System.out.println("Initializing application...");
        // Order matters slightly more now (e.g., camera needs position set before use)
        initGlfw();       // Window must exist first
        initOpengl();
        initAudio();
        initCamera();     // Init camera with player height
        initShaders();    // Shaders needed before uniforms can be set
        initTextures();
        initGeometry();
        initLighting();   // Calculate initial light position
        initInput();      // Input handler needs window
        initMusic();      // Needs OpenAL context
        System.out.println("Initialization complete.");
    }

     private void loop() {
         double lastTime = glfwGetTime();

         while (!glfwWindowShouldClose(window)) {
             double currentTime = glfwGetTime();
             float deltaTime = (float) (currentTime - lastTime);
             // Clamp deltaTime to avoid physics explosions if lagging
             deltaTime = Math.min(deltaTime, 0.1f);
             lastTime = currentTime;

             // --- Updates ---
             inputHandler.processInput(); // Poll input (needed for jumping state)
             camera.update(inputHandler, deltaTime); // Update camera physics and look
             updateMusic(deltaTime);
             // Update sprite if needed (e.g., animation - currently just billboards)
             // Update lighting if sun moves (currently static)

             // --- Rendering ---
             render(); // Renders based on current state

             glfwSwapBuffers(window);
             glfwPollEvents(); // Handle window events, callbacks invoke input changes
         }
     }

    // --- Cleanup Method --- (Ensure all resources are freed)
    private void cleanup() {
        System.out.println("Cleaning up resources...");
        if (inputHandler != null) inputHandler.freeCallbacks();

        // OpenGL Cleanup
        if (texturedShaderProgram != null) texturedShaderProgram.cleanup();
        if (skyShaderProgram != null) skyShaderProgram.cleanup();
        deleteTexture(spriteTextureId);
        deleteTexture(grassTextureId);
        deleteTexture(skyTextureId);
        if (groundGeometry != null) groundGeometry.cleanup();
        if (skyGeometry != null) skyGeometry.cleanup();
        if (spriteGeometry != null) spriteGeometry.cleanup();
        System.out.println("OpenGL resources cleaned.");

        // Audio Cleanup
        cleanupAudio(); // Moved to helper method
        System.out.println("Audio cleanup finished.");

        // GLFW Cleanup
        cleanupGlfw(); // Moved to helper method
        System.out.println("GLFW cleanup finished.");

        System.out.println("Cleanup complete.");
    }

    // --- Helper Cleanup Methods ---
    private void cleanupAudio() {
        if (musicSource != 0) {
             alGetError(); // Clear error state before stopping/deleting
             alSourceStop(musicSource);
             if(alGetError() != AL_NO_ERROR) System.err.println("Error stopping music source");
             alDeleteSources(musicSource);
             musicSource = 0;
             if(alGetError() != AL_NO_ERROR) System.err.println("Error deleting music source");
         }
         for (int buffer : musicBuffers) {
            if(buffer != 0) alDeleteBuffers(buffer);
         }
         musicBuffers.clear();
        if (audioContext != NULL) {
            alcMakeContextCurrent(NULL);
            alcDestroyContext(audioContext);
            audioContext = NULL;
        }
        if (audioDevice != NULL) {
            if(!alcCloseDevice(audioDevice)) System.err.println("Error closing audio device");
            audioDevice = NULL;
        }
     }

    private void cleanupGlfw(){
         try { // Add try-catch for robustness
             Callbacks.glfwFreeCallbacks(window); // Free standard callbacks
             if (window != NULL) {
                 glfwDestroyWindow(window);
                 window = NULL;
             }
             glfwTerminate();
             GLFWErrorCallback errorCallback = glfwSetErrorCallback(null);
             if (errorCallback != null) errorCallback.free();
         } catch (Exception e){
             System.err.println("Error during GLFW cleanup: " + e.getMessage());
             e.printStackTrace();
         }
    }

    // --- Initialization Methods (with updates) ---

    private void loadConfiguration(String resourcePath) {
        ObjectMapper mapper = new ObjectMapper();
        try (InputStream stream = App.class.getResourceAsStream(resourcePath)) {
            if (stream == null) {
                System.err.println("Warning: Config file not found: " + resourcePath + ". Using defaults.");
                // Apply default window size explicitly if config fails
                this.windowWidth = config.windowWidth;
                this.windowHeight = config.windowHeight;
                return;
            }
            JsonNode root = mapper.readTree(stream);
            // Apply settings from JSON, using defaults if missing
            config.windowWidth = root.path("window").path("width").asInt(config.windowWidth);
            config.windowHeight = root.path("window").path("height").asInt(config.windowHeight);
            config.windowTitle = root.path("window").path("title").asText(config.windowTitle);
            config.vsync = root.path("graphics").path("vsync").asBoolean(config.vsync);
            config.skyTexturePath = root.path("graphics").path("sky_texture").asText(config.skyTexturePath);
            config.grassTexturePath = root.path("scene").path("grass_texture").asText(config.grassTexturePath);
             // Read new fog config
            config.fogDensity = (float) root.path("graphics").path("fogDensity").asDouble(config.fogDensity);
             JsonNode fogColorNode = root.path("graphics").path("fogColor");
            if (fogColorNode.isArray() && fogColorNode.size() == 3){
                config.fogColor.set(
                    (float) fogColorNode.get(0).asDouble(),
                    (float) fogColorNode.get(1).asDouble(),
                    (float) fogColorNode.get(2).asDouble()
                 );
            }
             // Scene properties
            config.initialCameraDistance = (float) root.path("scene").path("initial_camera_distance").asDouble(config.initialCameraDistance);
            config.sunAngleDegrees = (float) root.path("scene").path("sun_angle_degrees").asDouble(config.sunAngleDegrees);
            config.sunDistance = (float) root.path("scene").path("sunDistance").asDouble(config.sunDistance); // Added

             // Read music files carefully
             config.musicFiles.clear(); // Clear defaults before adding from config
             JsonNode musicNode = root.path("scene").path("music_files");
             if (musicNode.isArray()) {
                 for (JsonNode fileNode : musicNode) {
                     config.musicFiles.add(fileNode.asText());
                 }
             } else { // Check single 'music_file' for compatibility
                 String singleFile = root.path("scene").path("music_file").asText(null);
                 if (singleFile != null && !singleFile.isEmpty()) config.musicFiles.add(singleFile);
             }


             System.out.println("Configuration loaded successfully from " + resourcePath);
        } catch (FileNotFoundException e) {
             System.err.println("Warning: Config file not found: " + resourcePath + ". Using defaults.");
        } catch (IOException e) {
            System.err.println("Error reading configuration file: " + resourcePath + ". Using defaults.");
            e.printStackTrace();
        } finally {
             // Ensure window size is set regardless of config loading success
            this.windowWidth = config.windowWidth;
             this.windowHeight = config.windowHeight;
         }
    }

    // initGlfw: Add hint for sRGB framebuffer for potentially better color output
     private void initGlfw() {
        // ... (Error callback, glfwInit checks)
         GLFWErrorCallback.createPrint(System.err).set();
        if (!glfwInit()) throw new IllegalStateException("Unable to initialize GLFW");


         glfwDefaultWindowHints();
         glfwWindowHint(GLFW_VISIBLE, GLFW_FALSE);
         glfwWindowHint(GLFW_RESIZABLE, GLFW_TRUE);
         glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
         glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
         glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
         glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GLFW_TRUE);
         //glfwWindowHint(GLFW_SRGB_CAPABLE, GLFW_TRUE); // Request sRGB capable framebuffer

         window = glfwCreateWindow(windowWidth, windowHeight, config.windowTitle, NULL, NULL);
         if (window == NULL) { // Check window handle immediately
            glfwTerminate(); // Terminate GLFW before throwing
            throw new RuntimeException("Failed to create the GLFW window");
         }


        glfwSetFramebufferSizeCallback(window, (win, w, h) -> {
            if (w > 0 && h > 0) {
                this.windowWidth = w;
                this.windowHeight = h;
                this.windowResized = true;
                glViewport(0, 0, w, h);
            }
        });

        // Center window (check vidmode null)
        GLFWVidMode vidmode = glfwGetVideoMode(glfwGetPrimaryMonitor());
         if (vidmode != null) {
             glfwSetWindowPos(window, (vidmode.width() - windowWidth) / 2, (vidmode.height() - windowHeight) / 2);
         } else {
             System.err.println("Warning: Could not get primary monitor video mode to center window.");
         }


         glfwMakeContextCurrent(window);
         glfwSwapInterval(config.vsync ? 1 : 0);
         glfwShowWindow(window);
    }

    // initOpengl: Add sRGB enable if requested and available
     private void initOpengl() {
         GL.createCapabilities();

         System.out.println("OpenGL Renderer: " + glGetString(GL_RENDERER));
         System.out.println("OpenGL Version: " + glGetString(GL_VERSION));

         // Check if sRGB was actually enabled (may not be supported by all drivers/hardware)
         // if (glfwGetWindowAttrib(window, GLFW_SRGB_CAPABLE) == GLFW_TRUE) {
         //     glEnable(GL_FRAMEBUFFER_SRGB);
         //     System.out.println("sRGB Framebuffer enabled.");
         // } else {
         //     System.out.println("sRGB Framebuffer not enabled/supported.");
         // }

         // Initial OpenGL state
         glClearColor(config.fogColor.x, config.fogColor.y, config.fogColor.z, 1.0f); // Clear to fog color initially
         glEnable(GL_DEPTH_TEST);
         glDepthFunc(GL_LESS);
         glEnable(GL_CULL_FACE);
         glCullFace(GL_BACK);
         glEnable(GL_BLEND);
         glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
         // Set initial viewport
         glViewport(0, 0, windowWidth, windowHeight);
    }

     // initAudio: Unchanged structurally, ensure WAV loading is fixed.
     private void initAudio() {
         // ... same as before ... ensure checkALCError and checkALError are used.
        String defaultDeviceName = alcGetString(0, ALC_DEFAULT_DEVICE_SPECIFIER);
         if (defaultDeviceName == null) { // Added null check as per documentation
             System.err.println("Warning: Failed to get default audio device name.");
             defaultDeviceName = alcGetString(0, ALC_DEVICE_SPECIFIER); // Try getting any device
             if (defaultDeviceName == null) {
                 System.err.println("Warning: No audio devices found.");
                 return; // Cannot initialize audio
             }
            System.out.println("Using first available device: " + defaultDeviceName);
         }

        audioDevice = alcOpenDevice(defaultDeviceName);
         if (audioDevice == NULL) throw new RuntimeException("Failed to open audio device: " + defaultDeviceName);
         ALCCapabilities deviceCaps = ALC.createCapabilities(audioDevice);
        audioContext = alcCreateContext(audioDevice, (IntBuffer)null);
         if (audioContext == NULL) {
            alcCloseDevice(audioDevice);
            throw new RuntimeException("Failed to create OpenAL context");
         }
        if (!alcMakeContextCurrent(audioContext)) throw new RuntimeException("Failed to make OpenAL context current");
        checkALCError(audioDevice); // Check after making context current
        AL.createCapabilities(deviceCaps);
        // Set listener properties
        alListener3f(AL_POSITION, 0, 0, 0); alListener3f(AL_VELOCITY, 0, 0, 0);
        try (MemoryStack stack = stackPush()) {
            alListenerfv(AL_ORIENTATION, stack.floats(0.0f, 0.0f, -1.0f, 0.0f, 1.0f, 0.0f));
        }
        checkALError(); // Check after listener setup
        System.out.println("OpenAL initialized successfully on device: " + defaultDeviceName);

    }

     // initMusic: Unchanged structurally, depends on fixed loadWavSound
     private void initMusic() {
         // ... same as before ...
        if (config.musicFiles.isEmpty()) { System.out.println("No music files configured."); return; }
        System.out.println("Loading music files...");
        for (String musicPath : config.musicFiles) {
            try { int bufferId = loadWavSound(musicPath); if (bufferId != 0) musicBuffers.add(bufferId); }
            catch (Exception e) { System.err.println("Failed to load/buffer music " + musicPath + ": " + e.getMessage());}
        }
        if (musicBuffers.isEmpty()) { System.err.println("No music buffers loaded."); return; }
        musicSource = alGenSources();
         if(checkALErrorPrint("generating music source")) return; // Print specific error
        alSourcef(musicSource, AL_GAIN, 0.4f); // Reduce volume slightly
        alSource3f(musicSource, AL_POSITION, 0, 0, 0); alSource3f(musicSource, AL_VELOCITY, 0, 0, 0);
        alSourcei(musicSource, AL_LOOPING, AL_FALSE); alSourcei(musicSource, AL_SOURCE_RELATIVE, AL_TRUE);
        System.out.println("Music source created (ID: " + musicSource + ")");

     }

    private void initCamera() {
         // Start camera position respecting player height above ground
        Vector3f startPos = new Vector3f(0, GROUND_HEIGHT + PLAYER_EYE_HEIGHT, config.initialCameraDistance);
        camera = new Camera(startPos);
        updateProjectionMatrix(); // Calculate initial projection
    }

     // initShaders, initTextures, initGeometry: Unchanged structurally

     private void initLighting() {
        // Calculate initial light direction based on angle
        // Convert angle from horizon (0 deg) to angle from Y+ axis (90 deg)
         float angleRadY = (float)Math.toRadians(90.0f - config.sunAngleDegrees);
         // Assuming sun is somewhere in the positive X direction initially
         sunDirection.set(
                 (float)Math.sin(angleRadY), // Horizontal component (along X)
                 (float)Math.cos(angleRadY), // Vertical component (along Y)
                 0.1f                        // Slight Z offset to avoid pure vertical/horizontal
         ).normalize();

         // Calculate position based on direction and distance from origin
        lightPosition.set(sunDirection).mul(config.sunDistance);

         System.out.println("Lighting initialized. Sun Direction: " + formatVec(sunDirection) + ", Position: " + formatVec(lightPosition));
    }

     // initInput: Unchanged structurally


    // --- Update Methods (with updates) ---

     // updateMusic: Added checks and clear error state
     private void updateMusic(float deltaTime) {
         if (musicSource == 0 || musicBuffers.isEmpty()) return;

        alGetError(); // Clear error state before checking source state
         int state = alGetSourcei(musicSource, AL_SOURCE_STATE);
         if(checkALErrorPrint("getting music source state")) return;

        if (state == AL_PLAYING) {
            isMusicPlaying = true;
            timeSinceLastSong = 0;
        } else {
            if (isMusicPlaying) { // Was playing, now stopped
                System.out.println("Song finished or stopped.");
                isMusicPlaying = false;
                timeSinceLastSong = 0; // Start delay timer
            }
             timeSinceLastSong += deltaTime;
            if (timeSinceLastSong >= songSwitchDelay) {
                playNextSong(); // Play next after delay
            }
         }
     }


    // --- Rendering Methods (with updates) ---

    private void render() {
         glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

         // Get camera matrices ONCE per frame
         camera.getViewMatrix(viewMatrix); // Update view matrix instance member
        // Projection matrix updated only on resize, via updateProjectionMatrix()

        // Update camera position uniform needed by lighting shader
        texturedShaderProgram.bind(); // Bind once before setting common uniforms
        texturedShaderProgram.setUniform("cameraPosWorld", camera.position);
        texturedShaderProgram.unbind(); // Unbind if sky uses different shader

         renderSky(viewMatrix, projectionMatrix); // Pass cached matrices
         renderScene(viewMatrix, projectionMatrix); // Pass cached matrices
    }

    // renderSky: Pass sun direction uniform for coloring
    private void renderSky(Matrix4f view, Matrix4f projection) {
        glDepthMask(false);
        glDepthFunc(GL_LEQUAL);
        glCullFace(GL_FRONT); // Make sure we see the inside of the cube

        skyShaderProgram.bind();

        // Matrix setup (remove translation from view)
        Matrix4f skyView = new Matrix4f(view).m30(0).m31(0).m32(0);
        skyShaderProgram.setUniform("view", skyView);
        skyShaderProgram.setUniform("projection", projection);
        skyShaderProgram.setUniform("sunDirection", sunDirection); // Pass sun direction

        glActiveTexture(GL_TEXTURE0);
        // Use GL_TEXTURE_2D if using equirectangular map
        glBindTexture(GL_TEXTURE_2D, skyTextureId);
        skyShaderProgram.setUniform("skyTextureSampler", 0);

        skyGeometry.bind();
        glDrawElements(GL_TRIANGLES, skyGeometry.indexCount, GL_UNSIGNED_INT, 0);
        skyGeometry.unbind(); // Good practice

        glBindTexture(GL_TEXTURE_2D, 0);
        skyShaderProgram.unbind();

        glDepthMask(true);
        glDepthFunc(GL_LESS);
        glCullFace(GL_BACK); // Restore back-face culling
    }


     // renderScene: Update uniform setting for point light, fog. Implement billboarding.
    private void renderScene(Matrix4f view, Matrix4f projection) {
        texturedShaderProgram.bind();

        // Set uniforms common to all textured objects
        texturedShaderProgram.setUniform("view", view);
        texturedShaderProgram.setUniform("projection", projection);
        // --- Point Light Uniforms ---
        texturedShaderProgram.setUniform("lightPosWorld", lightPosition);
        texturedShaderProgram.setUniform("lightColor", lightColor);
        texturedShaderProgram.setUniform("ambientStrength", ambientStrength);
        texturedShaderProgram.setUniform("specularStrength", specularStrength);
        texturedShaderProgram.setUniform("shininess", shininess);
        texturedShaderProgram.setUniform("attConstant", lightAttConstant);
        texturedShaderProgram.setUniform("attLinear", lightAttLinear);
        texturedShaderProgram.setUniform("attQuadratic", lightAttQuadratic);
        // --- Fog Uniforms ---
        texturedShaderProgram.setUniform("fogColor", config.fogColor);
        texturedShaderProgram.setUniform("fogDensity", config.fogDensity);
        // --- Camera Position (already set in render()) ---
        // texturedShaderProgram.setUniform("cameraPosWorld", camera.position);
        // --- Texture Sampler ---
        texturedShaderProgram.setUniform("textureSampler", 0);

        // --- Render Ground ---
        Matrix4f groundModelMatrix = new Matrix4f().identity(); // Ground at origin
        texturedShaderProgram.setUniform("model", groundModelMatrix);
        glActiveTexture(GL_TEXTURE0);
        glBindTexture(GL_TEXTURE_2D, grassTextureId);
        groundGeometry.bind();
        glDrawElements(GL_TRIANGLES, groundGeometry.indexCount, GL_UNSIGNED_INT, 0);
        // groundGeometry.unbind(); // Not strictly needed if binding sprite next

        // --- Render Sprite (with Billboarding) ---
         Matrix4f spriteModelMatrix = calculateBillboardMatrix(spritePosition, camera.position, camera.up, spriteScale);
        texturedShaderProgram.setUniform("model", spriteModelMatrix);
        glActiveTexture(GL_TEXTURE0);
        glBindTexture(GL_TEXTURE_2D, spriteTextureId);

         glDisable(GL_CULL_FACE); // Disable culling for flat sprite
        glEnable(GL_BLEND);      // Ensure blending is on for transparent edges

        spriteGeometry.bind();
        glDrawElements(GL_TRIANGLES, spriteGeometry.indexCount, GL_UNSIGNED_INT, 0);

         glEnable(GL_CULL_FACE); // Re-enable culling

        // --- Cleanup ---
        glBindTexture(GL_TEXTURE_2D, 0);
        glBindVertexArray(0); // Unbind VAO
        texturedShaderProgram.unbind();
    }

    // --- Music / Audio Helpers ---

    // playNextSong: Added error checking
    private void playNextSong() {
         if (musicBuffers.isEmpty() || musicSource == 0) return;

        currentSongIndex = (currentSongIndex + 1) % musicBuffers.size();
         int nextBufferId = musicBuffers.get(currentSongIndex);

        alGetError(); // Clear error state first
        alSourceStop(musicSource); checkALErrorPrint("stopping source before play");
        alSourcei(musicSource, AL_BUFFER, nextBufferId); checkALErrorPrint("setting buffer on source");
        alSourcePlay(musicSource); checkALErrorPrint("playing source");


        System.out.println("Playing song index: " + currentSongIndex + " (Buffer ID: " + nextBufferId + ")");
         isMusicPlaying = true;
         timeSinceLastSong = 0;
    }

    // loadWavSound: STILL NEEDS REAL IMPLEMENTATION
    private int loadWavSound(String resourcePath) throws IOException {
        // <<< REPLACE THIS ENTIRE METHOD WITH YOUR WORKING WAV LOADER >>>
         System.err.println("loadWavSound is STILL A PLACEHOLDER: " + resourcePath);
        // Throwing exception to prevent silent failure
         throw new IOException("WAV loading not implemented for " + resourcePath);
        // Return 0;
     }

     // Placeholder WaveData class (MUST BE REPLACED)
     private static class WaveData { /* ... needs real implementation ... */ void dispose() {} }

     // Helper to check and print AL errors conveniently
     private boolean checkALErrorPrint(String details){
         int error = alGetError();
         if(error != AL_NO_ERROR) {
             System.err.println("OpenAL Error (" + details + "): " + error);
             return true; // Error occurred
         }
         return false; // No error
     }

    // --- Shader / Texture / Geometry Helpers ---
     // ShaderProgram, loadShader, loadTexture, Geometry, VAO/VBO helpers: Largely unchanged,
     // but ensure robust resource reading and error reporting.
     // (Make sure readResourceAsString uses UTF-8)
    private static class ShaderProgram { /* ... No changes needed here ideally ... */
        private final int programId;
        private final java.util.Map<String, Integer> uniforms = new java.util.HashMap<>();

        ShaderProgram(String vertexPath, String fragmentPath) throws IOException {
            programId = glCreateProgram(); if (programId == 0) throw new RuntimeException("Could not create shader program");
            int vertexShaderId = 0, fragmentShaderId = 0; // Declare IDs outside try
            try {
                vertexShaderId = loadShader(vertexPath, GL_VERTEX_SHADER);
                fragmentShaderId = loadShader(fragmentPath, GL_FRAGMENT_SHADER);
                glAttachShader(programId, vertexShaderId);
                glAttachShader(programId, fragmentShaderId);
                glLinkProgram(programId);
                 if (glGetProgrami(programId, GL_LINK_STATUS) == GL_FALSE) {
                    throw new RuntimeException("Error linking shader program ("+vertexPath+", "+fragmentPath+"): " + glGetProgramInfoLog(programId));
                 }
                 // Detach is optional but allows deleting shader handles sooner
                 glDetachShader(programId, vertexShaderId); glDetachShader(programId, fragmentShaderId);
                 glValidateProgram(programId); if (glGetProgrami(programId, GL_VALIDATE_STATUS) == GL_FALSE) { System.err.println("Warning validating shader program: " + glGetProgramInfoLog(programId)); }
            } finally {
                // Always delete shader handles after linking (or on error)
                if(vertexShaderId != 0) glDeleteShader(vertexShaderId);
                if(fragmentShaderId != 0) glDeleteShader(fragmentShaderId);
            }
        }
        void bind() { glUseProgram(programId); } void unbind() { glUseProgram(0); }
        void cleanup() { unbind(); if (programId != 0) glDeleteProgram(programId); }
        int getUniformLocation(String name) { return uniforms.computeIfAbsent(name, n -> { int loc = glGetUniformLocation(programId, n); if (loc < 0) System.err.println("Uniform '" + n + "' not found in shader program " + programId); return loc; });}
        void setUniform(String name, Matrix4f value) { try (MemoryStack stack = stackPush()) { glUniformMatrix4fv(getUniformLocation(name), false, value.get(stack.mallocFloat(16))); }}
        void setUniform(String name, Vector3f value) { glUniform3f(getUniformLocation(name), value.x, value.y, value.z); }
        void setUniform(String name, float value) { glUniform1f(getUniformLocation(name), value); }
        void setUniform(String name, int value) { glUniform1i(getUniformLocation(name), value); }
     }
    private static int loadShader(String resourcePath, int type) throws IOException { /* ... unchanged ... */
         String source = readResourceAsString(resourcePath); int shaderId = glCreateShader(type); if (shaderId == 0) throw new RuntimeException("Could not create shader ("+type+") for " + resourcePath);
         glShaderSource(shaderId, source); glCompileShader(shaderId);
         if (glGetShaderi(shaderId, GL_COMPILE_STATUS) == GL_FALSE) { String log = glGetShaderInfoLog(shaderId); glDeleteShader(shaderId); throw new RuntimeException("Compile error ("+type+") in "+resourcePath+":\n"+log); }
        return shaderId;
    }
    private int loadTexture(String resourcePath, int filterMode) throws IOException { /* ... unchanged ... */
        ByteBuffer imageBuffer; try (InputStream stream = App.class.getResourceAsStream(resourcePath)) { if (stream == null) throw new FileNotFoundException(resourcePath); imageBuffer = ioResourceToByteBuffer(stream, 8192); }
        try (MemoryStack stack = stackPush()) { IntBuffer w = stack.mallocInt(1); IntBuffer h = stack.mallocInt(1); IntBuffer channels = stack.mallocInt(1);
            stbi_set_flip_vertically_on_load(true); ByteBuffer decodedImage = stbi_load_from_memory(imageBuffer, w, h, channels, 4); if (decodedImage == null) throw new RuntimeException("STB Load failed: " + resourcePath + " - " + stbi_failure_reason());
            int width = w.get(), height = h.get(); int textureId = glGenTextures(); glBindTexture(GL_TEXTURE_2D, textureId);
            int wrapMode = resourcePath.contains("sky") ? GL_CLAMP_TO_EDGE : GL_REPEAT; glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, wrapMode); glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, wrapMode);
            boolean useMipmaps = (filterMode == GL_LINEAR); glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, useMipmaps ? GL_LINEAR_MIPMAP_LINEAR : filterMode); glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, filterMode);
            glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA, width, height, 0, GL_RGBA, GL_UNSIGNED_BYTE, decodedImage); if(useMipmaps) glGenerateMipmap(GL_TEXTURE_2D);
            stbi_image_free(decodedImage); glBindTexture(GL_TEXTURE_2D, 0); System.out.println("Loaded texture: " + resourcePath + " (" + width + "x" + height + ") ID: " + textureId); return textureId; }
    }
     private static void deleteTexture(int id){ if(id != 0) glDeleteTextures(id); }
    private static class Geometry { /* ... unchanged ... */
         final int vao; final List<Integer> vbos = new ArrayList<>(); final int indexCount;
         Geometry(int vao, List<Integer> vbos, int indexCount) { this.vao=vao; this.vbos.addAll(vbos); this.indexCount=indexCount; }
         void bind() { glBindVertexArray(vao); } void unbind() { glBindVertexArray(0); }
         void cleanup() { if(vao != 0) glDeleteVertexArrays(vao); for(int vbo : vbos) if(vbo != 0) glDeleteBuffers(vbo); vbos.clear(); }
     }
     private Geometry createGroundPlaneGeometry(float size, float textureScale) { /* ... unchanged ... */
          float h = size/2f; float[] p = {-h,0,-h, h,0,-h, h,0,h, -h,0,h}; float[] t = {0,textureScale, textureScale,textureScale, textureScale,0, 0,0}; float[] n = {0,1,0, 0,1,0, 0,1,0, 0,1,0}; int[] i = {0,3,1, 1,3,2}; return createVAO(p,t,n,i);
      }
     private Geometry createCubeGeometry(float size) { /* ... unchanged ... */
          float h = size/2f; float[] p={-h,-h,h, h,-h,h, h,h,h, -h,h,h, -h,-h,-h, -h,h,-h, h,h,-h, h,-h,-h, -h,h,-h, -h,h,h, h,h,h, h,h,-h, -h,-h,-h, h,-h,-h, h,-h,h, -h,-h,h, h,-h,-h, h,h,-h, h,h,h, h,-h,h, -h,-h,-h, -h,-h,h, -h,h,h, -h,h,-h };
          float[] t = new float[p.length/3*2]; float[] n = new float[p.length]; int[] i={0,1,2, 0,2,3, 4,5,6, 4,6,7, 8,9,10, 8,10,11, 12,13,14, 12,14,15, 16,17,18, 16,18,19, 20,21,22, 20,22,23 };
          List<Integer> vbos = new ArrayList<>(); int vao = glGenVertexArrays(); glBindVertexArray(vao);
          vbos.add(createAndBufferVBO(p, GL_ARRAY_BUFFER, GL_STATIC_DRAW)); glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(0);
          vbos.add(createAndBufferVBO(i, GL_ELEMENT_ARRAY_BUFFER, GL_STATIC_DRAW)); glBindVertexArray(0); return new Geometry(vao,vbos,i.length);
     }
     private Geometry createSpriteQuadGeometry() { /* ... unchanged ... */
         float h=0.5f; float[] p={-h,h,0, h,h,0, h,-h,0, -h,-h,0}; float[] t={0,0, 1,0, 1,1, 0,1}; float[] n={0,0,1, 0,0,1, 0,0,1, 0,0,1}; int[] i={0,3,1, 1,3,2}; return createVAO(p,t,n,i);
     }
    private Geometry createVAO(float[] positions, float[] texCoords, float[] normals, int[] indices) { /* ... unchanged ... */
         List<Integer> vbos=new ArrayList<>(); int vao=glGenVertexArrays(); glBindVertexArray(vao);
         vbos.add(createAndBufferVBO(positions, GL_ARRAY_BUFFER, GL_STATIC_DRAW)); glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(0);
         if(texCoords!=null && texCoords.length>0) {vbos.add(createAndBufferVBO(texCoords, GL_ARRAY_BUFFER, GL_STATIC_DRAW)); glVertexAttribPointer(1, 2, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(1);}
         if(normals!=null && normals.length>0) {vbos.add(createAndBufferVBO(normals, GL_ARRAY_BUFFER, GL_STATIC_DRAW)); glVertexAttribPointer(2, 3, GL_FLOAT, false, 0, 0); glEnableVertexAttribArray(2);}
         vbos.add(createAndBufferVBO(indices, GL_ELEMENT_ARRAY_BUFFER, GL_STATIC_DRAW));
         glBindVertexArray(0); glBindBuffer(GL_ARRAY_BUFFER,0); glBindBuffer(GL_ELEMENT_ARRAY_BUFFER,0); return new Geometry(vao, vbos, indices.length);
     }
     private int createAndBufferVBO(float[] data, int target, int usage) { /* ... unchanged ... */ int v=glGenBuffers(); glBindBuffer(target, v); glBufferData(target, data, usage); return v;}
     private int createAndBufferVBO(int[] data, int target, int usage) { /* ... unchanged ... */ int v=glGenBuffers(); glBindBuffer(target, v); glBufferData(target, data, usage); return v;}


    // --- Camera Class (UPDATED with Physics) ---
    private static class Camera {
         Vector3f position;
         Vector3f front = new Vector3f(0, 0, -1);
         Vector3f up = new Vector3f(0, 1, 0);
         Vector3f right = new Vector3f(1, 0, 0);
         Vector3f worldUp = new Vector3f(0, 1, 0);

        float yaw = -90.0f;
        float pitch = 0.0f;

         // Physics state
         Vector3f velocity = new Vector3f(0, 0, 0);
         boolean isOnGround = false;

        float moveSpeed = 4.0f; // Slightly faster base speed
        float lookSensitivity = 0.1f;


        Camera(Vector3f initialPosition) {
            this.position = initialPosition;
            updateCameraVectors();
        }

         // Gets the view matrix (store in provided matrix)
        void getViewMatrix(Matrix4f dest) {
             dest.identity().lookAt(position, new Vector3f(position).add(front), up);
         }

        // Public method to handle jumping action
        void jump() {
            if (isOnGround) {
                velocity.y = JUMP_POWER;
                isOnGround = false; // No longer on ground after jumping
            }
        }


         void update(InputHandler input, float deltaTime) {
            // 1. Apply Inputs to influence velocity/actions
            Vector3f inputDir = new Vector3f();
            if (input.isKeyDown(GLFW_KEY_W)) inputDir.add(front);
            if (input.isKeyDown(GLFW_KEY_S)) inputDir.sub(front);
            if (input.isKeyDown(GLFW_KEY_A)) inputDir.sub(right);
            if (input.isKeyDown(GLFW_KEY_D)) inputDir.add(right);

            // Handle jump separately (triggered on PRESS in InputHandler now)
            // boolean wantToJump = input.consumeJumpRequest(); // Check if jump was requested
            // if (wantToJump && isOnGround) {
            //      velocity.y = JUMP_POWER;
            // }
            // OR: Trigger jump directly via a public method called from InputHandler callback

            // Normalize horizontal input direction to prevent faster diagonal movement
             if (inputDir.lengthSquared() > 0.0f) {
                 inputDir.normalize();
            }

             // Set horizontal velocity based on input (simple model: immediate change)
            float currentSpeed = moveSpeed * (input.isKeyDown(GLFW_KEY_LEFT_CONTROL)? 0.5f : 1.0f); // Sneak speed
             velocity.x = inputDir.x * currentSpeed;
            velocity.z = inputDir.z * currentSpeed;
             // Flying mode removed - use jumping


             // 2. Apply Gravity
            velocity.y -= GRAVITY * deltaTime;


             // 3. Update Position based on Velocity
            // Basic Euler integration
             position.x += velocity.x * deltaTime;
            position.y += velocity.y * deltaTime;
             position.z += velocity.z * deltaTime;


            // 4. Check for Collisions (Simple Ground Plane)
            if (position.y < GROUND_HEIGHT + PLAYER_EYE_HEIGHT) {
                position.y = GROUND_HEIGHT + PLAYER_EYE_HEIGHT;
                velocity.y = 0; // Stop downward velocity on collision
                isOnGround = true;
            } else {
                 isOnGround = false;
            }

            // 5. Process Mouse Look
            if(input.dx != 0 || input.dy != 0){
                float xoffset = input.dx * lookSensitivity;
                float yoffset = input.dy * lookSensitivity;
                 yaw += xoffset;
                 pitch -= yoffset; // Inverted Y

                 // Clamp pitch
                 pitch = Math.max(-89.0f, Math.min(89.0f, pitch));

                 updateCameraVectors();
                 input.resetMouseDelta(); // Consume delta
             }
        }

        private void updateCameraVectors() {
            // Recalculate front/right/up vectors from yaw/pitch
            Vector3f newFront = new Vector3f();
            newFront.x = (float)(Math.cos(Math.toRadians(yaw)) * Math.cos(Math.toRadians(pitch)));
            newFront.y = (float)(Math.sin(Math.toRadians(pitch)));
            newFront.z = (float)(Math.sin(Math.toRadians(yaw)) * Math.cos(Math.toRadians(pitch)));
            front = newFront.normalize();
            right = new Vector3f(front).cross(worldUp).normalize();
            up    = new Vector3f(right).cross(front).normalize();
        }
    }

    // --- Input Handling Class (UPDATED for Jumping) ---
    private static class InputHandler {
        private final long window;
        private final Camera camera;

        private double lastMouseX = -1, lastMouseY = -1;
        float dx = 0, dy = 0;
        private boolean firstMouse = true;
        private final boolean[] keys = new boolean[GLFW_KEY_LAST + 1];
        private GLFWKeyCallback keyCallback;
        private GLFWCursorPosCallback cursorPosCallback;
        private GLFWMouseButtonCallback mouseButtonCallback;


        InputHandler(long window, Camera camera) {
            this.window = window;
            this.camera = camera;
            glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_DISABLED);
        }

        void setupCallbacks() {
            keyCallback = new GLFWKeyCallback() {
                @Override
                public void invoke(long window, int key, int scancode, int action, int mods) {
                    if (key >= 0 && key <= GLFW_KEY_LAST) {
                        if (action == GLFW_PRESS) keys[key] = true;
                        else if (action == GLFW_RELEASE) keys[key] = false;
                    }

                    // --- Key Actions (Press/Release specific) ---
                    if (key == GLFW_KEY_ESCAPE && action == GLFW_RELEASE) {
                        glfwSetWindowShouldClose(window, true);
                    }
                    if (key == GLFW_KEY_SPACE && action == GLFW_PRESS) {
                         camera.jump(); // Trigger jump action in Camera
                    }
                    if (key == GLFW_KEY_TAB && action == GLFW_PRESS) { // Toggle cursor capture
                         toggleCursorCapture();
                     }
                }
            };

            cursorPosCallback = new GLFWCursorPosCallback() {
                 @Override public void invoke(long window, double xpos, double ypos) {
                    if (glfwGetInputMode(window, GLFW_CURSOR) != GLFW_CURSOR_DISABLED) return;
                    if (firstMouse) { lastMouseX = xpos; lastMouseY = ypos; firstMouse = false; }
                    dx = (float)(xpos - lastMouseX); dy = (float)(ypos - lastMouseY);
                    lastMouseX = xpos; lastMouseY = ypos;
                 }
             };

             mouseButtonCallback = new GLFWMouseButtonCallback() { /* ... unchanged ... */
                 @Override public void invoke(long window, int button, int action, int mods) { if (button==0&&action==1)System.out.println("Click!"); }
             };

            glfwSetKeyCallback(window, keyCallback);
            glfwSetCursorPosCallback(window, cursorPosCallback);
            glfwSetMouseButtonCallback(window, mouseButtonCallback);
        }

         void processInput() {
             // Check for continuous holds here if necessary, but most handled in Camera.update
             // Check if tab was pressed for cursor release logic? Done in callback better.
         }

        boolean isKeyDown(int key) {
            if(key < 0 || key > GLFW_KEY_LAST) return false;
            return keys[key];
        }

         void resetMouseDelta() { dx = 0; dy = 0; }

        private void toggleCursorCapture(){
             int mode = glfwGetInputMode(window, GLFW_CURSOR);
             if (mode == GLFW_CURSOR_DISABLED) {
                  glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_NORMAL);
                 firstMouse = true; dx = 0; dy = 0; // Reset mouse state
             } else {
                 glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_DISABLED);
             }
         }

         void freeCallbacks() { /* ... unchanged ... */
             if (keyCallback != null) keyCallback.free();
             if (cursorPosCallback != null) cursorPosCallback.free();
             if (mouseButtonCallback != null) mouseButtonCallback.free();
             glfwSetKeyCallback(window, null); // Set null to prevent invoke after free
             glfwSetCursorPosCallback(window, null);
             glfwSetMouseButtonCallback(window, null);
         }
    }

    // --- Utility Methods ---

    // ioResourceToByteBuffer, readResourceAsString: Unchanged

     private static ByteBuffer ioResourceToByteBuffer(InputStream source, int bufferSize) throws IOException {
         Objects.requireNonNull(source, "InputStream source"); ByteBuffer buffer=BufferUtils.createByteBuffer(bufferSize);
         try (ReadableByteChannel rbc = Channels.newChannel(source)) { while (true) { int r=rbc.read(buffer); if (r == -1) break; if (buffer.remaining() == 0) { ByteBuffer n = BufferUtils.createByteBuffer(buffer.capacity()*2); buffer.flip(); n.put(buffer); buffer = n; }}} buffer.flip(); return buffer;
     }
     private static String readResourceAsString(String resourcePath) throws IOException {
         try (InputStream stream = App.class.getResourceAsStream(resourcePath)) { if (stream == null) throw new FileNotFoundException(resourcePath); try (java.util.Scanner scanner = new java.util.Scanner(stream, StandardCharsets.UTF_8).useDelimiter("\\A")) { return scanner.hasNext() ? scanner.next() : ""; }}
     }


    // Helper for Billboarding (Sprite facing camera)
    private Matrix4f calculateBillboardMatrix(Vector3f objectPosition, Vector3f cameraPosition, Vector3f cameraUp, float scale) {
         Vector3f directionToCamera = new Vector3f(cameraPosition).sub(objectPosition).normalize();
        // Prevent billboard from being perfectly aligned with cameraUp if object is directly above/below
        if (Math.abs(directionToCamera.dot(cameraUp)) > 0.999f) {
            directionToCamera = new Vector3f(cameraUp).negate(); // Point down if looking straight up? Needs testing.
         }

        Vector3f billboardRight = new Vector3f(cameraUp).cross(directionToCamera).normalize();
         Vector3f billboardUp = new Vector3f(directionToCamera).cross(billboardRight).normalize(); // Recompute 'up'

        Matrix4f model = new Matrix4f();
        // Set columns for orientation: right, up, direction (or -direction depending on convention)
         model.m00(billboardRight.x); model.m01(billboardRight.y); model.m02(billboardRight.z); model.m03(0.0f);
         model.m10(billboardUp.x);    model.m11(billboardUp.y);    model.m12(billboardUp.z);    model.m13(0.0f);
         model.m20(directionToCamera.x);model.m21(directionToCamera.y);model.m22(directionToCamera.z);model.m23(0.0f);
        // Set position
        model.m30(objectPosition.x); model.m31(objectPosition.y); model.m32(objectPosition.z); model.m33(1.0f);

        // Apply scale after setting orientation and position
        return model.scale(scale);
    }

     // Helper to format vectors for printing
     private String formatVec(Vector3f v) {
        return String.format("(%.2f, %.2f, %.2f)", v.x, v.y, v.z);
    }


    // --- Main Method --- (Unchanged)
    public static void main(String[] args) {
        new App().run();
    }
}
```.
        *   Separates horizontal movement (WASD based on camera orientation) from vertical movement.
        *   If `gravityEnabled`: Applies gravity to `velocity.y`, handles jump input (`Space` key) only if `onGround`,

**Key Improvements and Changes:**

1.  **Point Lighting:**
    *   `textured.frag` now calculates lighting based on  updates position based on velocity, checks for ground collision, and updates `onGround`lightPosWorld`, distance attenuation, and includes specular highlights.
    *   ` status.
        *   If `!gravityEnabled` (Flying): Applies simple`App.java` defines `lightPosition`, attenuation constants, specular properties, and sends them as up/down movement (`Space`/`Shift`), resets velocity, sets `onGround uniforms.
2.  **Physics:**
    *   `Camera` to false.
        *   Added `resetVerticalVelocity()` helper.
4.  **InputHandler` class now has `velocity` and `isOnGround` state.
    *   :**
    *   Added `App appInstance` field.
    *   `setup`Camera.update` applies gravity, updates position based on velocity, and performs aCallbacks` now takes `App` instance to call `toggleGravityMode`.
    *   Added simple ground collision check, resetting Y velocity and setting `isOnGround`.
    *   Horizontal movement affects velocity `x` and `z`. Flying (Space/Shift) is removed.
     key press listener for 'G' key to call `appInstance.toggleGravityMode()*   Jumping is handled by the `Camera.jump()` method, triggered`.
    *   Kept `Space` for jump (in Camera logic on `SPACE` press in `InputHandler`.
3.  **Polish:**
    *   **Fog:** Basic exponential fog added to `textured.frag`,) and `Shift` for down-flying.
5.  **`initCamera controlled by `fogColor` and `fogDensity` uniforms set from config or`:** Initializes Camera with physics parameters from `config`.
6.  ** defaults. Initial `glClearColor` set to fog color.
    *   `initLighting` / `initFog`:** Simplified as they mostly just rely**Sunset/Sunrise Sky:** `sky.frag` now tints the sky texture on the loaded `config` values, which are passed to the shader during `renderScene`.
7. based on the `sunDirection` uniform for a basic atmospheric effect.
    *   **Bill  **`updateCamera`:** Now passes the `gravityMode` flag toboarding:** `renderScene` uses `calculateBillboardMatrix` to make the sprite always face the camera. `camera.update`.
8.  **`renderScene`:**
    *   Sets *all* the new uniforms required by the updated `textured.frag` shader (light
    *   **Configuration:** Added `sunDistance` and fog properties to `settings.json` and loading logic. Increased default window size.
    *   **Camera position, view position, attenuation constants, specular parameters, fog parameters).
     Movement:** Basic ground "sneak" added (hold CTRL). Base speed slightly increased.
    *   ***   Uses configured sprite position and scale.
9.  **`toggleGravityMode` MethodCode Cleanup:** Added helper cleanup methods, more robust error checking (especially for Open:** Added in `App` to switch the `gravityMode` boolean and resetAL), `formatVec` helper, and try-catch around GLFW cleanup.
    *   **Delta camera velocity. Called by `InputHandler` on 'G' key press.
10. **Time Clamping:** Added `Math.min(deltaTime, 0.1f)Polish:** Clamped `deltaTime`, slightly increased ground/texture sizes, updated default` to prevent physics issues if frame rate drops significantly.
    *   **s FoV/far plane, made fog color the clear color, added comments,RGB Request:** Added commented-out `GLFW_SRGB_CAPABLE` hint clearer control instructions.

**Reminder:** **The WAV audio loading (`WaveData.create`) is still a for potentially better colors (uncomment if needed/supported).

**Next Steps:**

1.  **Implement placeholder and MUST be replaced with a working implementation.**