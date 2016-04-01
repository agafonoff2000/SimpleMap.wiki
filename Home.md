###Welcome to the SimpleMap wiki!

This is fully workable sample project on C# for Visual Studio 2012 or above. You can download and run SimpleMap.exe. Or download and compile the source code.

SimpleMap/ExampleForms/FrmMapDownloader.cs demonstrates how to download google map area as single image (GetFullMapThread function) or how to cache google map on local disk (DownloadThread function).

SimpleMap/ExampleForms/Controls/MapCtl.cs demostrates how to draw cached google map images to screen with custom objects as lines, bitmaps etc.

The problem, project solve:
   1. Fast image(gif,png,jpg) draw to screen trhough GDI+ written pure on C# without any direct mapping to WinApi.
   2. Double buffering technology, all image changes draw into memory buffer and then changes apply to the screen.
   3. Download map images from google.
   4. Support google map coordinate system through sub classes and operators.
      a. Translate google coordinates to longitude and latitude. 
      b. Translate longitude and latitude to google coordinates.
   5. Cache google map files on disk.
   6. Download google image file cache to local storage.
   7. Save google map as one image.
   8. Base classes to draw any map layers.
   9. Spatial in-memory index with fast search by coordinates based on google map coordinate system.
   10. Spatial index tuning.
   11. Spatial index supported objects are: Point, Line, Rectangle, Poligon(patially suppoted).

Sample demonstrates how You can use maps in your projects.
It is absolutely free for use.

Thanx.