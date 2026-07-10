# element-ui table实现滚动页面table头部固定顶部效果

```html
<template>
  <div class="home">
    <div style="width: 1600px; margin: 20px">
      <el-table
          ref="table"
          :data="tableData"
          border
          :class="{is_fixed: isFixed}">
        <el-table-column v-for="(item, index) in tableTitle" :key="index" :prop="item.colCode" :label="item.colName">
        </el-table-column>
      </el-table>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      tableData: [],
      tableTitle: [{colCode: 'id', colName: 'ID'}, {colCode: 'name', colName: '名称'}],
      isFixed: false
    }
  },
  created() {
    window.addEventListener('scroll', this.scrollHandle)
    this.iniData()
  },
  destroyed() {
    window.removeEventListener('scroll', this.scrollHandle)
  },
  methods: {
    iniData() {
      for (let i = 1; i <= 100; i++) {
        this.tableData.push({id: i, name: 'name' + i})
      }
    },
    scrollHandle() {
      const scrollTop = window.pageYOffset || document.documentElement.scrollTop || document.body.scrollTop
      const tableOffsetTop = this.$refs['table'].$el.offsetTop
      this.isFixed = scrollTop > tableOffsetTop
    }
  }
}
</script>

<style>
.is_fixed .el-table__header-wrapper{
  position: fixed;
  top: 0;
  z-index: 99;
}
</style>
```
