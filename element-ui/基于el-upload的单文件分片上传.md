# 基于el-upload的单文件分片上传

网络请求工具使用axios  
```html
<template>
    <div class="dashboard-editor-container">
        <el-upload
                class="upload-demo"
                action=""
                ref="upload"
                :file-list="fileList"
                :limit="1"
                :on-change="handleChange"
                :on-remove="handleRemove"
                :before-upload="beforeUploadHandle"
                :auto-upload="autoUpload"
                :http-request="multipartUpload"
                accept=""
        >
            <el-button slot="trigger" size="small" type="primary">选取文件</el-button>
            <el-button v-if="!autoUpload" style="margin-left: 10px" size="small" type="success" @click="submitForm">开始上传</el-button>
        </el-upload>
        <el-progress :percentage="percentage"></el-progress>
    </div>
</template>

<script>
  export default {
    props: {
      autoUpload: {
        type: Boolean,
        default: false
      },
      filePath: {
        type: String,
        default: 'packages'
      },
      chunkSize: {
        type: Number,
        default: 1048576
      },
      uploadUrl: {
        type: String,
        default: '/upload'
      },
      mergeUrl: {
        type: String,
        default: '/upload/merge'
      }
    },
    data() {
      return {
        fileList: [],
        file: null,
        percentage: 0, // 进度条百分比
        chunkList: [],
        uploadStatus: '',
        uuid: '',
      }
    },
    destroyed() {
      this.uploadStatus = 'stop'
    },
    methods: {
      submitForm() {
        this.$refs.upload.submit()
      },
      // 切片上传
      multipartUpload() {
        if (!this.file) {
          this.$message.error('请选择文件')
          return
        }
        this.uuid = this.guid()
        this.chunkList = []
        const chunkLength = Math.ceil(this.file.size / this.chunkSize)

        let start = 0
        for (let i = 0; i < chunkLength; i++) {
          const item = {
            chunk: this.file.slice(start, start + this.chunkSize),
            fileName: `chunk_${this.uuid}_${i}`,
            status: 'waiting'
          }
          start += this.chunkSize
          this.chunkList.push(item)
        }
        this.percentage = 0
        this.submitChunk()
      },
      // 发送请求
      async submitChunk() {
        this.uploadStatus = 'uploading'
        for (let i = 0; i < this.chunkList.length; i++) {
          if (this.chunkList[i].status === 'uploaded') {
            continue
          }
          const formData = new FormData()
          formData.append('chunk', this.chunkList[i].chunk)
          formData.append('fileName', this.chunkList[i].fileName)
          await this.$axios({
            url: this.uploadUrl,
            method: 'post',
            headers: { 'Content-Type': 'multipart/form-data' },
            data: formData
          }).then(res => {
            if (res.data.code === 200) {
              this.percentage += (100 / this.chunkList.length) // 改变进度
              this.percentage = Math.min(99, parseFloat(this.percentage.toFixed(1)))
              this.chunkList[i].status = 'uploaded'
              // 上传完毕
              if (this.chunkList.length && this.chunkList.length === this.chunkList.filter(v => v.status === 'uploaded').length) {
               // 服务端合并分片，后端将chunk_${this.uuid}开头的文件按索引从小到大合并成一个文件即可
                this.$axios.post(this.mergeUrl, {
                  chunk: `chunk_${this.uuid}`,
                  chunkCount: this.chunkList.length,
                  fileName: this.genObjectName()
                }).then(res => {
                  if (res.data.code === 200) {
                    this.percentage = 100
                    const result = res.data.data
                    this.$emit('uploaded', {name: this.file.name, url: result.url, file_size: this.file.size})
                  }
                })
              }
            }
          })
        }
      },
      // 选择文件发生改变
      handleChange(file, fileList) {
        this.fileList = fileList.filter(row => row.uid === file.uid)
        this.file = file.raw
      },
      handleRemove(file, fileList) {
        this.percentage = 0
        this.uploadStatus = 'stop'
        this.fileList = []
        this.$emit('uploaded', {name: '', url: ''})
      },
      clearFiles() {
        this.$refs.upload.clearFiles()
        this.percentage = 0
        this.uploadStatus = 'stop'
        this.fileList = []
        this.$emit('uploaded', {name: '', url: ''})
      },
      genObjectName() {
        const date = new Date()
        return this.filePath + '/' + date.getFullYear() + '/' + (date.getMonth() + 1) + '/' + this.file.uid + '-' + this.file.name
      },
      beforeUploadHandle() {
        return true
      },
      // 生成唯一id
      guid() {
        const S4 = () => {
          return (((1+Math.random())*0x10000)|0).toString(16).substring(1);
        }
        return (S4()+S4()+"-"+S4()+"-"+S4()+"-"+S4()+"-"+S4()+S4()+S4());
      }
    }
  }
</script>
```
