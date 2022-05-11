# wpgu-mc-jni

This is the crate that Electrum talks to. It exposes functions that are specifically for dealing with data coming in from Minecraft, which it then processes and gives to wgpu-mc. It doesn't do anything special that any other crate couldn't, it just takes advantage of wpgu-mc's modularity.