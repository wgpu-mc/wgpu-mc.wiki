(Credit to @The-Minecraft-Scientist https://gist.github.com/The-Minecraft-Scientist/d2f8ceca8b82228b038156c00b391d85)

debug-entitlements.plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.cs.allow-jit</key>
    <true/>
    <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
    <true/>
    <key>com.apple.security.cs.disable-library-validation</key>
    <true/>
    <key>com.apple.security.cs.allow-dyld-environment-variables</key>
    <true/>
    <key>com.apple.security.cs.debugger</key>
    <true/>
    <key>com.apple.security.get-task-allow</key>
    <true/>
</dict>
</plist>
```

(Based on https://github.com/gfx-rs/wgpu/wiki/Debugging-with-Xcode and https://gist.github.com/T3sT3ro/e43b714ee6ca97ec4b0cb65fc606ffac)

    First, you will need a version of XCode. Version doesn't really matter here, as long as it supports your OS version and Metal frame capture. This guide is made with XCode 13.4
    Next, you'll need to make a new XCode project to wrap Java. Open to the XCode main menu and select "New Project," and when asked to select a template, select "External Build System," under "Other."
    In the next screen, the "Product Name" and "Organization Identifier" don't really matter, but the "build tool" field should be changed to something that returns exit code 0 (I use ls, but echo and the like work fine)
    Once you're in, navigate to Product > Scheme > Edit Scheme > Run (Product is in the middle of the menu bar) or press Shift+Cmd+,
    In a new Finder window, navigate to /Library/Java/JavaVirtualMachines. Open the folder of the jdk you wish to use and navigate within it to Contents/Home/bin.
    Back in XCode, open the "Executable" dropdown, select "Other," drag the "java" binary from your finder window over and choose it.
    Under Options, tick the box to "Use custom working directory" and set it to the absolute path to your Fabric environment's run folder.
    Next, navigate back to your IDE of choice. Find the "-classpath [many classes]" part and copy it in its entirety.
    Back in XCode again, under Arguments, click the little "+" button to add an argument, then paste the classpath your Java IDE used to launch the game.
    There are a few more command line arguments to add, to filter out the unnecessary ones, edit the "Minecraft Client" configuration and copy the entire "Add VM Options" field.
    Next, split that copy pasted string of arguments into single arguments. un tick the "Debug Exectuable" box in Info, and you should be set to run Minecraft with the play button.

Cursed Zone
So, you want to go further? Want to use lldb on your natives and take metal frame captures of a jvm process?

If you attempt to launch with debugger in the current state, the kernel will reject you because you are not cool enough :( (the real explanation is that macOS JVM builds request the hardened runtime, which explicitly disallows debuggers attaching.).
Editing JVM entitlements
we will have to do some extremely sus things to the java executable to allow attaching an lldb instance to it. Here's how:

    Before doing anything, make a copy of your preferrred jvm in /Library/Java/JavaVirtualMachines (e.g. make a copy of the .jdk file of the jdk you plan on using for shenanigans.). This JDK will be markedly less secure since any root level process can effectively view all of its memory, but it's just a block game so you're probably fine for development purposes.
    For our next trick, you will need jtool, so brew install jtool.
    First, download the debug-entitlements.plist file located in this gist. It contains all of the entitlements the JVM usually needs as well as the obscure com.apple.security.get-task-allow entitlement, which allows us to attach a debugger to it.
    Next, navigate to the bin folder of your copied jdk and run sudo jtool java --sign --ent [path-to-debug-entitlements.plist] --inplace.
    run sudo mv java java to please the eldritch unix demons macOS kernel (https://developer.apple.com/forums/thread/130313)
    Set your XCode run solution to use the new, cursed java executable and you should be able to debug Minecraft with lldb and take Metal frame captures for analysis
