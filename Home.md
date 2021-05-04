# Java Poet and libGDX

Java Poet. No, it’s not a way to bring a little Shakespeare into your libGDX projects. It’s a fantastic way to generate source code programmatically. Yes, that’s right. The future is here. Your code is gonna write the game for you! Well not exactly. We’re going to focus on something rather small and you can expand on these techniques on your own.

What we’re going to do is generate source code to create static references for our assets such as sound effects and texture regions. Why would we want to do this though? Well, think about how you use asset manager. You add your files to the assets folder. You create an asset manager and manually add the file paths to load. Put up a loading progress bar. Then, within your game loop, you retrieve those assets via a get method. Sure, that all works fine, but think about a project where you have hundreds of sound effects and animations.

The first hit you take is when you use `assetManager.get()`. String comparisons are expensive. You certainly do not want to do a lookup every single frame for every single entity. So, they tell you to cache the result. That’s okay, but think again about those hundreds of files. You’d have to manually write a few lines for every single asset. I actually found myself in this hell with my *libGDX vs Ray3K* jam game.

![image](https://user-images.githubusercontent.com/12948924/116798316-16922600-aaa3-11eb-87f9-a657fe277e99.png)

I had hundreds of animations, skins, and skeletons to deal with. If I had a better system, I might have had time to add a few more characters.

And then your sound engineer decides to rename a file. Now you’re a detective, trying to figure out why your game is suddenly not running. `Asset not loaded` What do you mean it’s not loaded? I typed it exactly… oh oh oh, it’s a capital L and it only breaks on certain platforms and doesn’t show up when you test locally. What the fuuuuuuuuu…

Using Java Poet resolves both of these issues. My idea is to generate a Resources source file with static references to every single asset you need. Coupled with automatic polling of your assets folder, you will never need to write another boiler plate line to load and cache your assets again. This has an added benefit of allowing autocomplete to help you. You no longer need to browse through your files again when you forget a name. Poet is going to handle all of our imports and make sure all the statements are going to be nice and clean. No mess from trying to concatenate a bunch of strings manually.

# Project Setup

So, download the [added-game](https://github.com/raeleus/Java-Poet-and-libGDX-Example/tree/added-game) branch from this repository. It’s a simple demonstration that uses Asset Manager for a few textures and sounds. Before we get into Java Poet, let’s write a template of sorts to follow. The idea is that we want it to generate this exact file for us every time we run a certain command. Let’s call it ResourcesTemplate for now and save it in the Core project. We make the fields for an asset manager, the sound effects and texture regions. These are useless without values though, so we’re going to make a method to create the asset manager and load the files. We’re using finishLoading() for simplicity here, but you should tie this to a progress bar loading screen on your own.

```java
public class ResourcesTemplate {
    public static AssetManager assetManager;
    public static Sound sfxFart;
    public static Sound sfxExcuseMe;
    public static Sound sfxGrunt;
    public static Sound sfxHey;
    public static AtlasRegion regionBalloon;
    public static AtlasRegion regionShocked;
    public static AtlasRegion regionUpset;
    public static AtlasRegion regionExclaim;
    
    public static void loadAssets() {
        assetManager = new AssetManager();
        assetManager.load("sfx/fart.mp3", Sound.class);
        assetManager.load("sfx/excuse-me.mp3", Sound.class);
        assetManager.load("sfx/grunt.mp3", Sound.class);
        assetManager.load("sfx/hey.mp3", Sound.class);
        assetManager.load("atlas/textures.atlas", TextureAtlas.class);
        assetManager.finishLoading();
        
        sfxFart = assetManager.get("sfx/fart.mp3");
        sfxExcuseMe = assetManager.get("sfx/excuse-me.mp3");
        sfxGrunt = assetManager.get("sfx/grunt.mp3");
        sfxHey = assetManager.get("sfx/hey.mp3");
        
        TextureAtlas textureAtlas = assetManager.get("atlas/textures.atlas");
        regionBalloon = textureAtlas.findRegion("balloon");
        regionShocked = textureAtlas.findRegion("shocked");
        regionUpset = textureAtlas.findRegion("upset");
        regionExclaim = textureAtlas.findRegion("exclaim");
    }
}
```

## Core

Let’s start using this in the game code. Open the Core class. To save space, we’ll do a static import of the Resources class.

```java
import static com.ray3k.javapoet.ResourcesTemplate.*;
```

Then we'll implement the resources throughout the "game" code.

```java
public class Core extends ApplicationAdapter {
    SpriteBatch spriteBatch;
    Array<Entity> entities;
    static Vector2 temp = new Vector2();
    
	@Override
	public void create () {
	    spriteBatch = new SpriteBatch();
	    entities = new Array<>();
	    loadAssets();
	    
	    for (int i = 0; i < 15; i++) {
	        Entity entity = new Entity();
	        temp.set(MathUtils.random(50), 0)
                    .rotateDeg(MathUtils.random(360));
	        entity.x = 10 + MathUtils.random(Gdx.graphics.getWidth() - 20);
            entity.y = 10 + MathUtils.random(Gdx.graphics.getHeight() - 20);
	        entity.deltaX = temp.x;
	        entity.deltaY = temp.y;
	        entity.region = regionBalloon;
	        entities.add(entity);
        }
	}

	@Override
	public void render () {
		float delta = Gdx.graphics.getDeltaTime();
		ScreenUtils.clear(0, 0, 0, 1);
		
		spriteBatch.begin();
		for (Entity entity : entities) {
		    entity.act(delta);
            entity.draw();
        }
		spriteBatch.end();
	}
	
	@Override
	public void dispose () {
	}
	
	public class Entity {
	    TextureRegion region;
	    float x;
	    float y;
	    float deltaX;
	    float deltaY;
	    
	    public void act(float delta) {
	        if (x < 0) {
	            deltaX *= -1;
	            region = regionBalloon;
	            sfxFart.play();
            } else if (x > Gdx.graphics.getWidth()) {
                deltaX *= -1;
	            region = regionUpset;
	            sfxGrunt.play();
            }
	        
            if (y < 0) {
                deltaY *= -1;
                region = regionShocked;
                sfxExcuseMe.play();
            } else if (y > Gdx.graphics.getHeight()) {
                deltaY *= -1;
                region = regionExclaim;
                sfxHey.play();
            }
            
            x += deltaX * delta;
            y += deltaY * delta;
        }
        
        public void draw() {
	        spriteBatch.draw(region, x, y);
        }
    }
}
```

Try running the game. With Idea you can create a run task by right clicking the DesktopLauncher and running the main method. 

![image](https://user-images.githubusercontent.com/12948924/116798045-bc906100-aaa0-11eb-87a6-1ec3dc6a4e95.png)

Or run the Gradle task.

![image](https://user-images.githubusercontent.com/12948924/116798057-df227a00-aaa0-11eb-8015-e95a5543de4f.png)

![image](https://user-images.githubusercontent.com/12948924/116797997-40961900-aaa0-11eb-86a7-8904be4366a6.png)

This technique consolidates all asset gathering and you can stop right here if you don’t care about automation. But let’s go deeper. First we have to make a new Gradle subproject. We could put our code generation in Desktop, but this is not stuff we want to ship with our actual game. Also, if you make a mistake and generate a bad file, you’ll have to fix the file manually before you can run poet again. Not good!

## Automation build.gradle

The secret to creating a new subproject is to just copy an existing one. Copy the folder for desktop and name it automation. Then open the automation build.gradle inside to make some modifications.

```groovy
sourceCompatibility = 1.8
sourceSets.main.java.srcDirs = [ "src/" ]
sourceSets.main.resources.srcDirs = ["../core/assets"]

project.ext.mainClassName = "com.ray3k.javapoet.automation.GenerateResources"
project.ext.assetsDir = new File("../core/assets")

task run(dependsOn: classes, type: JavaExec) {
    main = project.mainClassName
    classpath = sourceSets.main.runtimeClasspath
    standardInput = System.in
    workingDir = project.assetsDir
    ignoreExitValue = true
}

task debug(dependsOn: classes, type: JavaExec) {
    main = project.mainClassName
    classpath = sourceSets.main.runtimeClasspath
    standardInput = System.in
    workingDir = project.assetsDir
    ignoreExitValue = true
    debug = true
}

eclipse.project.name = appName + "-automation"
```

You’re just changing the main class here and switching desktop for automation. You don’t need the dist task.

## Root build.gradle

Now, let’s go to the build.gradle of the root project. Copy the block for desktop and make some more changes.

```groovy
...
project(":desktop") {
    apply plugin: "java-library"


    dependencies {
        implementation project(":core")
        api "com.badlogicgames.gdx:gdx-backend-lwjgl3:$gdxVersion"
        api "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
        
    }
}

project(":automation") {
    apply plugin: "java-library"


    dependencies {
        api "com.badlogicgames.gdx:gdx-backend-lwjgl3:$gdxVersion"
        api "com.badlogicgames.gdx:gdx-platform:$gdxVersion:natives-desktop"
        api 'com.squareup:javapoet:1.13.0'

    }
}

project(":core") {
    apply plugin: "java-library"


    dependencies {
        api "com.badlogicgames.gdx:gdx:$gdxVersion"
        
    }
}
```

Yes, we want access to libGDX, but we do not want to access the core project while we’re actively modifying it. Add the Java Poet dependency.

## .gitignore

While we're here, open the .gitignore file and make sure the automation build files don't get committed for our git users.

```
...
## Android Studio and Intellij and Android in general
/android/libs/armeabi/
/android/libs/armeabi-v7a/
/android/libs/arm64-v8a/
/android/libs/x86/
/android/libs/x86_64/
/android/gen/
.idea/
*.ipr
*.iws
*.iml
/android/out/
com_crashlytics_export_strings.xml
/desktop/out/
/automation/out/
...
```

## Root settings.gradle

The final step is to add to the settings.gradle in the root folder as well.

```groovy
include 'desktop', 'core', 'automation'
```

Load the gradle changes. Not too difficult…

# Resource Generator

It’s time to start working on the generator code. In the automation project, rename DesktopLauncher to GenerateResources and change the package to “com.ray3k.javapoet.automation”. 

![image](https://user-images.githubusercontent.com/12948924/116801407-8feb4200-aabe-11eb-9739-3f7fe89133e4.png)

Lets rip out all the Core stuff and make our own application adapter. Make a create method.

```java
...

public class GenerateResources extends ApplicationAdapter {
	public static void main (String[] arg) {
		Lwjgl3ApplicationConfiguration config = new Lwjgl3ApplicationConfiguration();
		new Lwjgl3Application(new GenerateResources(), config);
	}
    
    @Override
    public void create() {

    }

...
```

Great, a blank canvas. We need the path to our sound effects so we’ll use some fancy Java techniques to produce a FileHandle instance. This will be relative to our main project so we don’t have to worry when we move our root folder around or copy it onto other computers.

```java
FileHandle sfxPath = new FileHandle(Paths.get("core/assets/sfx").toFile());
```

Next we’ll collect the sound effects in the assets folder. We’re simply peeking in the folder and finding all the MP3 files.

```java
FileHandle[] sfxFiles = sfxPath.list("mp3");
```

And then we’ll create a TextureAtlas from the associated file and capture every TextureRegion.
```java
TextureAtlas textureAtlas = new TextureAtlas(Gdx.files.internal("atlas/textures.atlas"));
Array<AtlasRegion> regions = textureAtlas.getRegions();
```

## Automation with Java Poet

This is when we get into Java Poet. The actual [documentation](https://github.com/square/javapoet) is pretty good and I do recommend giving it a look over before you dive into this on your own. But for now, I’ll give you the quick and dirty version. Poet uses a builder pattern to generate code. So this is how we construct the basic class and make it public.

```java
TypeSpec.Builder typeSpecBuilder = TypeSpec.classBuilder("Resources")
        .addModifiers(Modifier.PUBLIC)
```

And this is how we add fields to the class. We’ll start with the asset manager.

```java
        .addField(AssetManager.class, "assetManager", Modifier.PUBLIC, Modifier.STATIC);
```

Continuing with all the sound effects.

```java
for (FileHandle sfxFile : sfxFiles) {
    typeSpecBuilder.addField(Sound.class,
            toVariableName("sfx" + upperFirstChar(sfxFile.nameWithoutExtension())),
            Modifier.PUBLIC, Modifier.STATIC);
}
```

Not every file name makes for a good variable name. Dash and space are a no go, for example. Let’s write a couple handy methods to clean up these names as we go along.

```java
private void create() {
   ...
}

private static String toVariableName(String name) {
    name = name.replaceAll("^[./]*", "").replaceAll("[\\\\/\\-\\s]", "_").replaceAll("['\"]", "");
    String[] splits = name.split("_");
    StringBuilder builder = new StringBuilder(splits[0]);
    for (int i = 1; i < splits.length; i++) {
        String split = splits[i];
        builder.append(Character.toUpperCase(split.charAt(0)));
        builder.append(split.substring(1));
    }
    
    return builder.toString();
}

private static String upperFirstChar(String string) {
    return Character.toUpperCase(string.charAt(0)) + string.substring(1);
}
```

After that we’ll do the same process for the texture regions we collected. Very easy stuff. You can see how this can be expanded to accommodate any kind of asset.

```java
for (AtlasRegion region : textureAtlas.getRegions()) {
    typeSpecBuilder.addField(AtlasRegion.class, 
            toVariableName("region" + upperFirstChar(region.name)), 
            Modifier.PUBLIC, Modifier.STATIC);
}
```

Making a method is a little more challenging, but it’s still relatively easy. Make the method public, static.

```java
MethodSpec.Builder methodSpecBuilder = MethodSpec.methodBuilder("loadAssets")
        .addModifiers(Modifier.PUBLIC, Modifier.STATIC)
```

We’ll create a statement here to set the assetmanager.

```java
        .addStatement("assetManager = new $T()", AssetManager.class);
```

Poet uses formatting very similar to String.format(). Notice that I am using a dollar sign place holder. $T stands for type and I pass in AssetManager.class as the argument. That ensures that the class name is entered correctly and all appropriate imports are handled. I can use as many placeholders and associated arguments as I want. If all goes well, we should have the same output as we had in our template.

Next is to loop through every sound and add the statement to load it.

```java
for (FileHandle sfxFile : sfxFiles) {
    methodSpecBuilder.addStatement("assetManager.load($S, $T.class)", "sfx/" + sfxFile.name(), Sound.class);
}
```

See that I’m passing in the path as a $S which inputs it as a String. It will take my file path and add appropriate escapes and quotes when it types the code. Then I pass in the Sound type.

We don’t really need to dynamically load different texture atlases because this example only needs one. That’s an exercise for the coder to do later. We’ll just add a simple statement here to load the one we added and to finish loading all assets.

```java
methodSpecBuilder.addStatement("assetManager.load(\"atlas/textures.atlas\", $T.class)", TextureAtlas.class)
        .addStatement("assetManager.finishLoading()");
```

Then we add statements to assign the sound variables. Variable names should be passed as literal values: $L.

```java
for (FileHandle sfxFile : sfxFiles) {
    methodSpecBuilder.addStatement("$L = assetManager.get($S)",
            toVariableName("sfx" + upperFirstChar(sfxFile.nameWithoutExtension())),
            "sfx/" + sfxFile.name());
}
```

The same for the texture regions.

```java
methodSpecBuilder.addStatement("$T textureAtlas = assetManager.get(\"atlas/textures.atlas\")",
        TextureAtlas.class);
for (AtlasRegion atlasRegion : regions) {
    methodSpecBuilder.addStatement("$L = textureAtlas.findRegion($S)",
            toVariableName("region" + upperFirstChar(atlasRegion.name)),
            atlasRegion.name);
}
```

What’s left to do is that we need to build the class and write it to a file. This is just a few statements at the end of our method. I don’t know what your environment is like, but my indentations are four spaces. So, don’t forget to set your preference here.

```java
typeSpecBuilder.addMethod(methodSpecBuilder.build());
JavaFile javaFile = JavaFile.builder("com.ray3k.javapoet", typeSpecBuilder.build())
        .indent("    ")
        .build();

FileHandle target = new FileHandle(Paths.get("core/src/com/ray3k/javapoet/Resources.java").toFile());
target.writeString(javaFile.toString(), false);
```

And finally, exit this temporary app. We only needed the GL thread for TextureAtlas.

```java
Gdx.app.exit();
```

# Testing and further steps

Let’s run this bad boy and see what kind of damage we’ve done. We can right click the generator file and execute it directly to create a run configuration.

![image](https://user-images.githubusercontent.com/12948924/116797940-ab932000-aa9f-11eb-976a-a576c3ca3c86.png)

Or we can use the gradle command.

![image](https://user-images.githubusercontent.com/12948924/116797951-cc5b7580-aa9f-11eb-94f2-44a987f551c8.png)

Either way, we should have a brand-new Resources file in our core project. We’ll compare to our template. If all things go well, it should almost be character for character the exact same file. If it’s not, go back to your generator code and massage it a little. If you’re satisfied, delete the ResourcesTemplate class. Go to your core project and correct the static import.

```java
import static com.ray3k.javapoet.Resources.*;
```

When you run your game, it should work like before.

![image](https://user-images.githubusercontent.com/12948924/116797997-40961900-aaa0-11eb-86a7-8904be4366a6.png)

Put your system to the test. Add some new sound files and make them squawk at intervals in the game. Modify the TextureAtlas. You can run the generator task manually every time you add a new asset, or you can automatically call it every time you run your game.

![image](https://user-images.githubusercontent.com/12948924/116798268-b602e900-aaa2-11eb-803f-1f8416a76111.png)

This is kind of wasteful though since your assets don’t usually change that often and it adds more time to get your run process going.

You’re done! You’ve made it to the end. To see the completed solution, clone the [completed-solution](https://github.com/raeleus/Java-Poet-and-libGDX-Example/tree/completed-solution) branch. The point of exercise is to expose you to the automation design pattern. It’s really up to you to make the most of it. I use it all the time when I work with my animations and data. It’s a matter of applying it to your own workflow. Keep the skies clear my fellow GDXers!