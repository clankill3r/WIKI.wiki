# Programming

 

### Change Wallpaper on Windows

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

`#java`


### Fullscreen Canvas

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

`#js` `#glsl` `#canvas`

### Fullscreen Bookmark

(cause browsers are broken pieces of shit...)

```js
javascript:document.getElementsByTagName('html')[0].mozRequestFullScreen();void(0)
```