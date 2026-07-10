# js 元素添加水印

```js
const watermark = {}

const setWatermark = (str, objArr) => {
  if (!objArr.length) {
    return
  }
  // 创建一个画布
  const can = document.createElement('canvas')
  // 设置画布的长宽
  can.width = 380
  can.height = 130

  const context = can.getContext('2d')
  // 旋转角度
  context.rotate(-15 * Math.PI / 180)
  context.font = '18px Vedana'
  // 设置填充绘画的颜色、渐变或者模式
  context.fillStyle = 'rgba(200, 200, 200, 0.40)'
  // 设置文本内容的当前对齐方式
  context.textAlign = 'left'
  // 设置在绘制文本时使用的当前文本基线
  context.textBaseline = 'bottom'
  // 在画布上绘制填色的文本（输出的文本，开始绘制文本的X坐标位置，开始绘制文本的Y坐标位置）
  context.fillText(str, 2, 126)

  const _class = 'watermark-123452384164-tail'
  const div = document.createElement('div')
  div.className = _class
  div.style.pointerEvents = 'none'
  div.style.top = '0px'
  div.style.left = '0px'
  div.style.position = 'absolute'
  div.style.zIndex = '1'
  div.style.width = '100%'
  div.style.height = '100%'
  div.style.background = 'url(' + can.toDataURL('image/png') + ') left top repeat'

  for (let i = 0; i < objArr.length; i++) {
    // 删除原已有水印
    const children = objArr[i].getElementsByClassName(_class)
    Array.from(children).forEach((child) => {
      objArr[i].removeChild(child)
    })
    objArr[i].appendChild(div.cloneNode(true))
  }
  setTimeout(() => {
    div.remove()
    can.remove()
  }, 1000)
}
// 通过id数组设置
watermark.setByIds = (str, idArr) => {
  const objArr = []
  for (let i = 0; i < idArr.length; i++) {
    const el = document.getElementById(idArr[i])
    if (el) {
      el.style.position = 'relative'
      objArr.push(el)
    }
  }
  setWatermark(str, objArr)
}
// 通过className设置
watermark.setByClass = (str, className) => {
  const objArr = []
  const els = document.getElementsByClassName(className)
  Array.from(els).forEach(el => {
    el.style.position = 'relative'
    objArr.push(el)
  })
  setWatermark(str, objArr)
}

export default watermark

```
