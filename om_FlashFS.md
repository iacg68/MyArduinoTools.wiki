# om::FlashFS

## Basic usage

1. flashFs is provided as global variable from the cpp file.
```
   #include <MyArduinoTools/FLashFS.h>
```
2. Open the device and check integrity (uses default device address 0x50), format the device and pass up to 9 characters as name:
```
   while(!flashFs.openDevice())
   {
     Serial.println("unknown data content");
     // return;	// keep previous content?
     flashFs.format("Game_1");
   }
```
3. Display the EEPROMs content (may be used as example how to do it in your project)
```
   flashFs.dir();
```
outputs something like:
```

```
4. Create and write a resource file, it will also recreate an existing file of that name:
```
   struct Position {
     int x, y, z;
   };
   int      age = 42;
   float    account = 25.36;
   uint32_t points = 3552234;
   char     name[15]; 
   position where;

   flashFs.createFile("Player", 200); // size may have been calculated before.
   flashFs.write(age);
   flashFs.write(account);
   flashFs.write(points);
   flashFs.write(name, 15);
   flashFs.write(where);
```
5. Enjoy the EEPROMs content again
```
   flashFs.dir();
```
outputs something like:
```

```
6. Some time later, read back the data:
```
   flashFs.openFile("Player"); // returns size, may be checked.
   age     = flashFs.read<int>();
   account = flashFs.read<float>();
   points  = flashFs.read<uint32_t>();
   flashFs.read(name, 15);
   where   = flashFs.read<Position>(where);
```
7. ... or remove the data:
```
   flashFs.deleteFile("Player");
```