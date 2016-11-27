# General

## Tag it
```
$ cd unijoysticle
$ git tag -a unijoysticle-v0.4.3
$ git push --tags
```

# Desktop binaries

## How generate a release build

```
$ cd unijoysticle/client_desktop
$ mkdir build
$ cd build
$ qmake ..
$ make -j8
```

## How to generate a Mac DMG

After generating a release build do:

```
$ cd bin/
$ macdeployqt "UniJoystiCle Controller.app" -appstore-compliant
$ cd UniJoystiCle\ Controller.app/Contents/PlugIns
$ mkdir gamepads
$ cd gamepads
$ cp ~/Qt/5.8/clang_64/plugins/gamepads/libdarwingamepad.dylib .
$ cd ../../../..
$ codesign -s "Mac Developer: Ricardo Quesada" -v --deep "UniJoystiCle Controller.app"
```

And then generate the DMG of the unijoysticle_controller-0.4.3 folder manually using [Disk Utility](http://stackoverflow.com/questions/367751/creating-a-dmg)

Optional: Use `-dmg` in `macdeployqt` to autogenerate the .dmg, but it won't have the needed plugins

## How to generate a Windows Zip file

After generating a release build do:

```
$ mkdir unijoysticle_controller-0.4.3
$ cd unijoysticle_controller-0.4.3
$ mv ../unijoysticle_controller.exe .
$ windeployqt.exe unijoysticle_controller.exe --no-quick-import --no-translations
$ cp /c/Qt/5.7/mingw53_32/bin/libgcc_s_dw2-1.dll .
$ cp /c/Qt/5.7/mingw53_32/bin/libwinpthread-1.dll .
$ cp /c/Qt/5.7/mingw53_32/bin/libstdc++-6.dll .
$ cp -R /c/Qt/5.7/mingw53_32/plugins/gamepads .
$ cd ..
$ zip -r unijoysticle_controller-0.4.3.win32.zip unijoysticle_controller-0.4.3
```
