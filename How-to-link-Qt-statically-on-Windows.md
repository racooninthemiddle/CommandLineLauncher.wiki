1. Download Qt sources from https://download.qt.io/archive/qt/5.8/5.8.0/single/ and unpack it to any folder. I unpacked it to "_D:\Qt\5.8\Static_", so I got a folder "D:\Qt\5.8\Static\qt-everywhere-opensource-src-5.8.0" with subfolders "coin", "gnuwin32", "qt3d" etc.

2. Create a folder for temporary build files. This folder must be different to the folder containing Qt sources. I created "D:\Qt\5.8\Static\build".

3. Install Perl. I used http://strawberryperl.com/

4. Run "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin\vcvars32.bat" to set the Visual Studio environment.

5. Go to folder "D:\Qt\5.8\Static\build" and run

`..\qt-everywhere-opensource-src-5.8.0\configure -static -release -prefix "D:\Qt\5.8\Static\msvc2015" -platform win32-msvc2015 -qt-zlib -qt-pcre -qt-libpng -qt-libjpeg -qt-freetype -sql-sqlite -sql-odbc -no-openssl -opensource -confirm-license -make libs -nomake tools -nomake examples -nomake tests -opengl desktop`

Here the "-prefix" parameter specifies the output path where Qt static libraries will be.
This configuration command can show warning "Note: No wayland-egl support detected. Cross-toolkit compatibility disabled."
It's OK.

6. Ensure you're still in the folder "D:\Qt\5.8\Static\build" and run

`nmake`

to build (it will take time) and then run

`nmake install`

to copy ".h" and ".lib" files to "D:\Qt\5.8\Static\msvc2015".

7. Run QtCreator, open "Options", go to tab "QtVersions" and add manual Qt version by specifying the location of "D:\Qt\5.8\Static\msvc2015\bin\qmake.exe" file. If it says "No qmlscene installed" it's OK because Qt is statically linked. Then open tab "Kits" and add a new configuration for static linking your project to Qt.