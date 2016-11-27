# General

## Tag it
```
$ cd unijoysticle
$ git tag -a unijoysticle-v0.4.0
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

- run `macdeployqt "UniJoystiCle Controller.app" -codesign=identity -appstore-compliant`

Example:
```
$ cd bin/
$ macdeployqt "UniJoystiCle Controller.app" -codesign="Mac Developer: Ricardo Quesada" -appstore-compliant
```

Alternatively, you can run `codesign` manually (in case macdeployqt crashes... which happens):
Example:
```
$ cd bin/
$ macdeployqt "UniJoystiCle Controller.app" -appstore-compliant
$ codesign -s "Mac Developer: Ricardo Quesada" -v --deep "UniJoystiCle Controller.app"
```

And then generate the DMG of the unijoysticle_controller-0.4.0 folder manually using [Disk Utility](http://stackoverflow.com/questions/367751/creating-a-dmg)

Optional: Use `-dmg` in `macdeployqt` to autogenerate the .dmg, but it won't have the examples

## How to generate a Windows Zip file

After generating a release build do:

```
$ mkdir unijoysticle_controller-0.4.0
$ cd unijoysticle_controller-0.4.0
$ mv ../unijoysticle_controller.exe .
$ windeployqt.exe unijoysticle_controller.exe --no-quick-import
$ cp /c/Qt/5.7/mingw53_32/bin/libgcc_s_dw2-1.dll .
$ cp /c/Qt/5.7/mingw53_32/bin/libwinpthread-1.dll .
$ cp /c/Qt/5.7/mingw53_32/bin/libstdc++-6.dll .
$ cp -R /c/Qt/5.7/mingw53_32/plugins/gamepads .
$ cd ..
$ zip -r unijoysticle_controller-0.4.0.win32.zip unijoysticle_controller-0.4.0
```

Optional: Use `--no-translations` in `windeployqt` to avoid adding translation files