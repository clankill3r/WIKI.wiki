# Programming

 

### Change Wallpaper on Windows
`#java`

Requires `jna-XXX.jar` and `jna-platform-XXX.jar` 
https://github.com/java-native-access/jna?tab=readme-ov-file#jna

```java
import java.awt.GraphicsDevice;
import java.awt.GraphicsEnvironment;
import java.util.HashMap;

import com.sun.jna.Native;
import com.sun.jna.NativeLibrary;
import com.sun.jna.platform.win32.WinDef.UINT_PTR;
import com.sun.jna.win32.StdCallLibrary;
import com.sun.jna.win32.W32APIFunctionMapper;
import com.sun.jna.win32.W32APITypeMapper;

public class WallpaperChanger {

    public interface SPI extends StdCallLibrary {

        long SPI_SETDESKWALLPAPER = 20;
        long SPIF_UPDATEINIFILE = 0x01;
        long SPIF_SENDWININICHANGE = 0x02;

        @SuppressWarnings("serial")

        SPI INSTANCE = (SPI) Native.loadLibrary("user32", WallpaperChanger.SPI.class, new HashMap<String, Object>() {

            {
                put(OPTION_TYPE_MAPPER, W32APITypeMapper.UNICODE);
                put(OPTION_FUNCTION_MAPPER, W32APIFunctionMapper.UNICODE);
            }

        });

        boolean SystemParametersInfo(UINT_PTR uiAction, UINT_PTR uiParam, String pvParam, UINT_PTR fWinIni);
    }



    public static void main(String[] args) {

        //
        // change background
        //
        String filename = "C:\\path\\to\\some\\image.png";

        SPI.INSTANCE.SystemParametersInfo(new UINT_PTR(SPI.SPI_SETDESKWALLPAPER), new UINT_PTR(0), filename, new UINT_PTR(SPI.SPIF_UPDATEINIFILE | SPI.SPIF_SENDWININICHANGE));        
    }

}
```


### Clipboard Test
`#java`

```java
import java.awt.datatransfer.*;
import java.awt.Toolkit;
import java.io.IOException;
import java.io.ObjectInput;
import java.io.ObjectOutput;
import java.io.Reader;

public class ClipBoardTest {


    public static void main(String[] args) {

        Clipboard clipboard = Toolkit.getDefaultToolkit().getSystemClipboard();

        Transferable content = clipboard.getContents(null);
        if (content != null) {

            DataFlavor[] dataFlavors = content.getTransferDataFlavors();

            for (DataFlavor df : dataFlavors) {
                System.out.println(df.getHumanPresentableName());
                System.out.println("---");
            }


            System.out.println(content.isDataFlavorSupported(DataFlavor.stringFlavor));
            System.out.println(content.isDataFlavorSupported(DataFlavor.imageFlavor));
            System.out.println(content.isDataFlavorSupported(DataFlavor.allHtmlFlavor));
            System.out.println(content.isDataFlavorSupported(DataFlavor.fragmentHtmlFlavor));
            System.out.println(content.isDataFlavorSupported(DataFlavor.selectionHtmlFlavor));
            System.out.println(content.isDataFlavorSupported(DataFlavor.javaFileListFlavor));


            DataFlavor myDF = new DataFlavor("application/pdf", "PDF");
            System.out.println(content.isDataFlavorSupported(myDF));

        }

        try {
            clipboard.getData(new DataFlavor() {

                @Override
                public String toString() {
                    System.out.println("toString");
                    return super.toString();
                }

                @Override
                public Reader getReaderForText(Transferable transferable) throws UnsupportedFlavorException, IOException {
                    System.out.println("getReaderForText");
                    return super.getReaderForText(transferable);
                }

                @Override
                public String getMimeType() {
                    System.out.println("getMimeType");
                    return super.getMimeType();
                }

                @Override
                public Class<?> getRepresentationClass() {
                    System.out.println("getRepresentationClass");
                    return super.getRepresentationClass();
                }

                @Override
                public String getHumanPresentableName() {
                    //System.out.println("getHumanPresentableName");
                    //return super.getHumanPresentableName();
                    return "PDF";
                }

                @Override
                public String getPrimaryType() {
                    System.out.println("getPrimaryType");
                    return super.getPrimaryType();
                }

                @Override
                public String getSubType() {
                    System.out.println("getSubType");
                    return super.getSubType();
                }

                @Override
                public String getParameter(String paramName) {
                    System.out.println("getParameter");
                    return super.getParameter(paramName);
                }

                @Override
                public void setHumanPresentableName(String humanPresentableName) {
                    System.out.println("setHumanPresentableName");
                    super.setHumanPresentableName(humanPresentableName);
                }

                @Override
                public boolean equals(Object o) {
                    System.out.println("equals");
                    return super.equals(o);
                }

                @Override
                public boolean equals(DataFlavor that) {
                    System.out.println("equals");
                    return super.equals(that);
                }

                @Override
                public boolean equals(String s) {
                    System.out.println("equals");
                    return super.equals(s);
                }

                @Override
                public int hashCode() {
                    System.out.println("hashCode");
                    return super.hashCode();
                }

                @Override
                public boolean match(DataFlavor that) {
                    System.out.println("match");
                    return super.match(that);
                }

                @Override
                public boolean isMimeTypeEqual(String mimeType) {
                    System.out.println("isMimeTypeEqual");
                    return super.isMimeTypeEqual(mimeType);
                }

                @Override
                public boolean isMimeTypeSerializedObject() {
                    System.out.println("isMimeTypeSerializedObject");
                    return super.isMimeTypeSerializedObject();
                }

                @Override
                public boolean isRepresentationClassInputStream() {
                    System.out.println("isRepresentationClassInputStream");
                    return super.isRepresentationClassInputStream();
                }

                @Override
                public boolean isRepresentationClassReader() {
                    System.out.println("isRepresentationClassReader");
                    return super.isRepresentationClassReader();
                }

                @Override
                public boolean isRepresentationClassCharBuffer() {
                    System.out.println("isRepresentationClassCharBuffer");
                    return super.isRepresentationClassCharBuffer();
                }

                @Override
                public boolean isRepresentationClassByteBuffer() {
                    System.out.println("isRepresentationClassByteBuffer");
                    return super.isRepresentationClassByteBuffer();
                }

                @Override
                public boolean isRepresentationClassSerializable() {
                    System.out.println("isRepresentationClassSerializable");
                    return super.isRepresentationClassSerializable();
                }

                @Override
                public boolean isRepresentationClassRemote() {
                    System.out.println("isRepresentationClassRemote");
                    return super.isRepresentationClassRemote();
                }

                @Override
                public boolean isFlavorSerializedObjectType() {
                    System.out.println("isFlavorSerializedObjectType");
                    return super.isFlavorSerializedObjectType();
                }

                @Override
                public boolean isFlavorRemoteObjectType() {
                    System.out.println("isFlavorRemoteObjectType");
                    return super.isFlavorRemoteObjectType();
                }

                @Override
                public boolean isFlavorJavaFileListType() {
                    System.out.println("isFlavorJavaFileListType");
                    return super.isFlavorJavaFileListType();
                }

                @Override
                public boolean isFlavorTextType() {
                    System.out.println("isFlavorTextType");
                    return super.isFlavorTextType();
                }

                @Override
                public synchronized void writeExternal(ObjectOutput os) throws IOException {
                    System.out.println("writeExternal");
                    super.writeExternal(os);
                }

                @Override
                public synchronized void readExternal(ObjectInput is) throws IOException, ClassNotFoundException {
                    System.out.println("readExternal");
                    super.readExternal(is);
                }

                @Override
                public Object clone() throws CloneNotSupportedException {
                    System.out.println("clone");
                    return super.clone();
                }
            });
        } catch (UnsupportedFlavorException e) {
            //e.printStackTrace();
            System.out.println(e);
        } catch (IOException e) {
            //e.printStackTrace();
            System.out.println(e);
        }

    }

}
```




### Fullscreen Canvas
`#js` `#glsl` `#canvas`

Note that the following warning is produced:

```
WebGL warning: drawArraysInstanced: Drawing without vertex attrib 0 array enabled forces the browser to do expensive emulation work when running on desktop OpenGL platforms, for example on Mac. It is preferable to always draw with vertex attrib 0 array enabled, by using bindAttribLocation to bind some always-used attribute to location 0.
```

![](Programming/fullscreen_canvas.png)

`index.html`

```html
<!DOCTYPE html>
<html lang="en">
<body style="margin: 0; overflow: hidden;">
<script src="full-screen.js"></script>
</body>
</html>
```

`full-screen.js`

```js
var canvas = document.body.appendChild(document.createElement('canvas'));
var gl = canvas.getContext('webgl2');
gl.viewport(0, 0, canvas.width = window.innerWidth, canvas.height = window.innerHeight);

var program = createProgram(glsl('shader-vertex'), glsl('shader-fragment'));
var mouse = program.createUniform('2f', 'mouse');
var res = program.createUniform('2f', 'u_resolution');
//res(1024, 1024);
gl.useProgram(program);

render();

listen("mousemove");

listen("touchstart");

function listen(eventType){
    window.addEventListener(eventType, function (e) {
        mouse(e.x, canvas.height - e.y);
        render();
    });
}

function render(){
    gl.drawArrays(gl.TRIANGLE_FAN, 0, 3);
}

function createShader(source, type) {
    var shader = gl.createShader(type);
    gl.shaderSource(shader, source);
    gl.compileShader(shader);
    if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS))
        throw new Error(gl.getShaderInfoLog(shader));
    return shader;
}

function createProgram(vertex, fragment) {
    var program = gl.createProgram();
    gl.attachShader(program, createShader(vertex, gl.VERTEX_SHADER));
    gl.attachShader(program, createShader(fragment, gl.FRAGMENT_SHADER));
    gl.linkProgram(program);
    
    program.createUniform = function (type, name) {
        var location = gl.getUniformLocation(program, name);
        return function (v1, v2, v3, v4) {
            gl['uniform' + type](location, v1, v2, v3, v4);
        }
    };
    
    return program;
}

function glsl(name) {
    var xhr = new XMLHttpRequest();
    xhr.open('get', name + '.glsl', false);
    xhr.send();
    return xhr.responseText;
}
```

`shader-fragment.glsl`

```glsl
#version 300 es
#ifdef GL_ES
precision mediump float;
#endif

// uniform vec2 u_resolution;
// uniform vec3 u_mouse;
// uniform float u_time;
uniform vec2 mouse;

out vec4 fragColor;

// f(x,y) = (~(((~y) | (x / 21)) * ((4 ^ y) % (~x)))) % 9
// f(x,y) = (-(((x | y) | (x / x)) / ((x / y) ^ (-x)))) % 5
// f(x,y) = ((((21 + x) % (y + x)) - ((6 % y) | (y * y))) - (((y + x) & (4 - x)) + ((x % 20) | (-y)))) % 8
// f(x,y) = (-(((-y) + (x ^ y)) * ((10 | x) + (y * 2)))) % 13
// f(x,y) = ((((x + y) | (x ^ x)) - ((x & 13) % (17 % y))) % (((4 | x) ^ (~y)) & ((x % y) / (~x)))) % 7


int fxy2pixel(ivec2 xy) {
    int x = xy.x;
    int y = xy.y;

    return (-(((-y) + (x ^ y)) * ((10 | x) + (y * 2)))) % 13; //(~(((~y) | (x / 21)) * ((4 ^ y) % (~x)))) % 9; //(~x | (x << 4));
}

void main( )
{
    vec2 inxy = vec2(gl_FragCoord.xy * (mouse / vec2(1024, 1024)) );
    int pxv = fxy2pixel( ivec2(inxy * vec2(1024, 1024) ) );
    fragColor = vec4(pxv, pxv, pxv, 1.0);
}
```

`shader-vertex.glsl`

```glsl
#version 300 es

precision highp float;

out vec2 texCoord;

void main(void) {
    float x = float((gl_VertexID & 1) << 2);
    float y = float((gl_VertexID & 2) << 1);
    texCoord.x = x * 0.5;
    texCoord.y = y * 0.5;
    gl_Position = vec4(x - 1.0, y - 1.0, 0, 1);
}
```

### Fullscreen Bookmark
`#js`

(cause browsers are broken pieces of shit...)

```js
javascript:document.getElementsByTagName('html')[0].mozRequestFullScreen();void(0)
```

### Prepare Videos/Images for ML
`#python` `#ml` `#data-set`

Pretty rough script to prepare footage for machine learning.
It resizes images and exports every n-th frame from video.

```py
import os
from subprocess import call
import cv2


root_folder = "/Volumes/SjoerdMol 1/NERD_FUNK/nerd_funk_1280x768/test/in"
export_folder_images = "/Volumes/SjoerdMol 1/NERD_FUNK/nerd_funk_1280x768/test/out"
export_folder_videos = "/Volumes/SjoerdMol 1/NERD_FUNK/nerd_funk_1280x768/test/out"

exported_files = {}

image_extensions = [
    "png",
    "jpg",
    "jpeg"
]

video_extensions = [
    "mp4",
    "avi",
    "mov"
]


def get_extension(file):
    if not "." in file:
        return None
    
    last_dot = file.rindex(".")
    extension = file[last_dot+1:]

    return extension


def image_function(path_to_file, export_file):

    print(f"working on {path_to_file}")

    call(["magick", "convert", path_to_file, "-geometry", "768x1280^", "-gravity", "center", "-extent", "768x1280", "-rotate", "-90", "-background", "white", "-flatten", "-strip", "-quality", "90", "-units", "pixelsperinch", "-density", "72x72", "-type", "TrueColor", "-colorspace", "sRGB", "-format", "jpg", export_file])

def video_function(path_to_file, export_file_base):

    print(f"working on {path_to_file}")

    vidcap = cv2.VideoCapture(path_to_file)
    count =0

    while vidcap.isOpened():
        ret, frame = vidcap.read()

        if ret:
            video_frame_file = f"{export_file_base}_{count}.jpg"
            cv2.imwrite(video_frame_file, frame)
            count += 150 #at 30 fps
            vidcap.set(1, count)
        else:
            vidcap.release()
            break

        image_function(video_frame_file, video_frame_file)

def main(image_function, video_function):

    global export_folder_images
    global export_folder_videos
    
    with open("export_log.txt", "r") as log:
        for line in log.readlines():
            exported_files[line] = 1

    with open("export_log.txt", "a") as log:
        
        for root, dirs, files in os.walk(root_folder):

            for file in files:
                key = f"{root}/{file}\n"

                if key in exported_files:
                    continue
                
                exported_files[key] = 1
                
                extension = get_extension(file)

                if extension is None:
                    continue
                
                if extension.lower() in image_extensions: # image
                    path_to_file = f"{root}/{file}"
                    export_name = str(hash(path_to_file))+".jpg"
                    export_file = f"{export_folder_images}/{export_name}"
                    image_function(path_to_file, export_file)
                elif extension.lower() in video_extensions: # video
                    path_to_file = f"{root}/{file}"
                    export_base = str(hash(path_to_file))
                    export_file_base = f"{export_folder_videos}/{export_base}"
                    video_function(path_to_file, export_file_base)

                log.write(key)
                log.flush()

        log.close()


    print("done")


if __name__ == "__main__":
    main(image_function, video_function)
```


### read_serial_for_string
`#arduino` `#serial`

Could be improved by:

1. The use of a buffer to avoid creating a new string on every char
2. Get rid of the global variables
3. Optionally a terminate character

```c++
String input_string = "";

boolean string_complete = false;



void setup() {
  Serial.begin(9600);  
}


void loop() {

  read_serial_for_string();

  if (string_complete) {
    // check input_string...


  }
}



void read_serial_for_string() {

  if (string_complete) {
    input_string = "";
    string_complete = false;
  }

  while (Serial.available()) {
    char inChar = (char)Serial.read();
    if (inChar == '\n') {
      string_complete = true;
      break;
    }
    else {
      input_string += inChar;
    }
  }
}
```

### unhex
`#arduino`

Only up to two characters cause I didn't need more...

```c++
int unhex(char a) {
  if (a >= 48 && a <= 57) return a - 48;
  if (a >= 65 && a <= 70) return a - 55;
  if (a >= 97 && a <= 102) return a - 87;
  return 0;
}


int get_hex(char a, char b) {
  int _a = unhex(a);
  int _b = unhex(b);
  return (_a * 16) + _b;
}
```

### BasilJS
`#basiljs`

**assign object style:**
```js
// 
try {
    app.selection[0].appliedObjectStyle = app.documents[0].objectStyles.item("CAPTION");
} 
catch(e){

};

// short with a bit more BasilJS:
b.selection().appliedObjectStyle = app.documents[0].objectStyles.item("CAPTION");
```

**test for overflow:**
```js
b.selection().overflows;
```

**fit frame to content:**
```js
b.selection().fit(FitOptions.frameToContent);
```

**apply paragraph style:**
```js
var story = b.selection().parentStory;

var captionStyle = app.documents[0].paragraphStyles.item("CAPTION");

for (var i = 0; i < story.paragraphs.length; i++) {
      story.paragraphs[i].appliedParagraphStyle = captionStyle;  
}
```

**place an image in a frame:**
```js
var frame = b.selection();
    frame.place(File(Folder.myDocuments+"/catalogtree/local_code/test_01/data/Export02-Processed/1-10064000 [Converted].pdf"), false);

frame.recompose(); // ! use recompose with text else it might go wrong
frame.fit(FitOptions.CONTENT_TO_FRAME);
frame.fit(FitOptions.CENTER_CONTENT);
frame.fit(FitOptions.PROPORTIONALLY);
frame.fit(FitOptions.FILL_PROPORTIONALLY);
frame.fit(FitOptions.FRAME_TO_CONTENT);
frame.fit(FitOptions.APPLY_FRAME_FITTING_OPTIONS);
```

**set content including the overflow:**
```js
textLabel.parentStory.contents = "";
```

### super fast perceptual color difference for 8-bit sRGB
`#color` `#language agnostic`

```js
// http://www.compuphase.com/cmetric.htm
function squared_color_distance(r1,g1,b1,r2,g2,b2) {
    var rmean = (r1 + r2) >> 2;
    var r = r2 - r1, g = g2 - g1, b = b2 - b1;
    return (((512 + rmean) * r * r) >> 8) + ((g * g) << 2) + (((767 - rmean) * b * b) >> 8);
}
```


### printing code
`#python` `#language agnostic`

```py
import os
from os import walk

print("---------")

folders = ["/java/projects/chain/src",
        "/java/projects/metron/src",
        "/java/projects/p5_terminal_graphics/src",
        "/java/projects/p5ui/src",
        "/java/projects/p5ui_atlas_editor/src",
        "/java/projects/p5ui_inspector/src",
        "/java/projects/sfjl/src",
        "/java/projects/sfjl_examples/src",
        "/java/projects/sfjl_p5/src",
        "/java/projects/sfjl_ui/src",
        "/java/projects/sfjl_ui_tests/src",
    ]

files = []

for f in folders:

    for (dirpath, dirnames, filenames) in walk(f):
        for file in filenames:
            if file.endswith(".java"):
                files.append({"dirpath": dirpath,"file": file})
            

for file in files:
    cmd = "enscript -1G --line-numbers -p out/"+file["file"]+".ps --font=Courier7 --highlight=java -c "+file["dirpath"]+"/"+file["file"]
    os.system(cmd)
```

### pdf to svg
`#inkscape` `#svg` `#pdf`

```shell
#!/bin/bash
FILES=/Data/CT_pack_circles/cci_tsp_pdf/*
for f in $FILES
do
	echo "Processing $f"
	inkscape \
  		--without-gui \
  		--file=$f \
  		--export-plain-svg=$f.svg 
done
```


### double-brace initializer
`#java`

- Does create an anonymous class!

```java
Foo foo = new Foo() {{
  color = red;
  name = "Fred";
  size = 42;
}};
```

### Method Reference
`#java`

```java
public static int fib(int n) {
    return n==0? 0: n==1? 1: fib(n-1)+fib(n-2);
}
```

Then, if you need a instance fulfilling a functional interface you can use a method reference:

```java
Function<Integer, Integer> fib = MyClass::fib;
```

### mm to pixels
`#pdf`

```java
float mm(float value) {
  float inches = value / 25.4;  // Convert millimeters to inches
  float pixels = inches * 72;   // Convert inches to pixels (assuming 72 pixels per inch)
  return pixels;
}
```