# vue使用pdfjs将pdf转图片

1、安装pdfjs  
```no
npm install pdfjs-dist --save
```
2、pdfToImg.vue 使用示例  
```html
<template>
  <div class="pdf">
    <img id="img-canvas" src="" />
  </div>
</template>

<script>
import * as PDFJS from 'pdfjs-dist';
import 'pdfjs-dist/build/pdf.worker.entry'

export default {
  mounted() {
    PDFJS.getDocument({
      url: '/build/2301100M1PP000.pdf' // pdf url
    }).promise.then((pdf) => {
      // 取第一页
      pdf.getPage(1).then((page) => {
        const scale = 1.0;
        const viewport = page.getViewport({ scale: scale, });
        // Support HiDPI-screens.
        const outputScale = window.devicePixelRatio || 1;

        const canvas = document.createElement('canvas');
        const context = canvas.getContext('2d');

        canvas.width = Math.floor(viewport.width * outputScale);
        canvas.height = Math.floor(viewport.height * outputScale);
        canvas.style.width = Math.floor(viewport.width) + "px";
        canvas.style.height =  Math.floor(viewport.height) + "px";
        const renderContext = {
          canvasContext: context,
          viewport: viewport
        };
        page.render(renderContext).promise.then(() => {
          const base64 = canvas.toDataURL("image/png", 1.0)
          document.getElementById('img-canvas').src=base64
          canvas.remove()
        }); //渲染生成
      });
    })
  }
}
</script>
```
