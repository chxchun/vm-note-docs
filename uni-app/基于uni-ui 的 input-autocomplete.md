# 基于uni-ui 的 input-autocomplete

```html
<template>
    <view class="input-auto-complete">
        <view class="iac-input-wrap">
            <view class="iac-input-mask">
                <uni-easyinput :disabled="disabled" :placeholder="placeholder" v-model="curInputValue" :value="curInputValue || defaultValue" @input="onInput"
                    @focus="onInputMaskTap" @iconClick="clearInput" clearSize="22"></uni-easyinput>
            </view>
        </view>
        <view v-if="isShow" class="str-auto-complete-container" :style="{width: containerWidth}">
            <view class="str-auto-complete-mask" @tap="onMaskTap"></view>
            <view v-for="(item, index) in srcDataList" :key="index" class="str-auto-complete-item"
                @tap="selectThisItem(item)">
                <slot name="label" :item="item">
                    {{item[itemKey]}}
                </slot>
            </view>
        </view>
    </view>
</template>

<script>
    export default {
        props: {
            placeholder: {
                type: String
            },
            // 执行自动补全时的防抖时间（毫秒）
            debounce: {
                type: Number,
                default: 300
            },
            //动态数据，需要返回Promise包装的数据
            loadData: Function,
            itemKey: {
                type: String,
                default: 'label'
            },
            // 其它查询参数
            extFilter: {
                type: Object,
                default: function () {
                    return {}
                }
            },
            disabled: {
                type: Boolean,
                default: false
            },
            defaultValue: {
                type: String,
                default: ''
            }
        },
        data() {
            return {
                srcDataList: [],
                inputMaskZindex: 9999,
                needShow: false,
                debounceTask: undefined,
                //当前时刻的输入值
                curInputValue: '',
                containerWidth: ''
            };
        },
        computed: {
            isShow() {
                return this.needShow && this.srcDataList.length > 0;
            }
        },
        watch: {
            curInputValue(newV) {
                if (!newV) {
                    this.$emit('selectItem', {})
                }
            },
            defaultValue(newV) {
                this.curInputValue = newV
            }
        },
        created() {
            if (this.loadData) {
                this.defultLoadData = this.loadData
            }
        },
        mounted() {
            // 选择框宽度
            const query = uni.createSelectorQuery().in(this)
            const self = this
            query.select('.input-auto-complete').boundingClientRect(data => {
                self.containerWidth = (data.width * 0.98) + 'px'
            }).exec()
        },
        methods: {
            //由外部使用用者重写loadData覆盖
            defultLoadData(value) {
                return Promise.resolve(this.srcDataList)
            },
            onInput(event) {
                let value = event
                this.doInput(value)
            },
            doInput(value) {
                this.curInputValue = value
                if (this.debounce) {
                    if (this.debounceTask !== undefined) clearTimeout(this.debounceTask);
                    this.debounceTask = setTimeout(() => {
                        return this.getData(value)
                    }, this.debounce)
                } else {
                    return this.getData(value)
                }
            },
            onInputMaskTap() {
                this.needShow = true
            },
            onMaskTap() {
                this.needShow = false
                this.inputMaskZindex = 9990
            },
            getData(value) {
                if (value.length < this.min) {
                    return
                }
                this.defultLoadData(value).then(data => {
                    this.srcDataList = data || []
                    if (value == this.curInputValue) {
                        this.needShow = true
                    } else {
                        this.needShow = false
                    }
                })
            },
            selectThisItem(item) {
                this.needShow = false
                this.curInputValue = item[this.itemKey]
                this.$emit('selectItem', item)
            },
            clearInput() {
                this.srcDataList = []
                this.curInputValue = ''
                this.$emit('selectItem', {})
            }
        }
    }
</script>

<style lang="scss" scoped>
    .iac-input-wrap {
        position: relative;
        width: 100%;
        height: 100%;
        min-height: 36px;
        border-radius: 20px;
    }

    .iac-input-mask {
        position: absolute;
        width: 100%;
        height: 100%;
    }

    .iac-input {
        position: absolute;
        width: 90%;
        height: 100%;
        z-index: 1;
        background-color: #f7f7f7;
        padding-left: 5px;
        padding-right: 30px;
        font-size: 14px;
        border-radius: 25px;
    }

    .iac-clear-btn {
        position: absolute;
        right: 5px;
        line-height: 2em;
        z-index: 1;
    }

    .str-auto-complete-mask {
        width: 100%;
        height: 100%;
        // background: rgba(0, 0, 0, 0.8);
        position: fixed;
        left: 0;
        top: 0;
        bottom: 0;
        right: 0;
    }

    .str-auto-complete-container {
        min-width: 15%;
        height: auto;
        border: 1px solid #f3f3f4;
        position: absolute;
        background: #fff;
        z-index: 998;

        .str-auto-complete-item {
            position: relative;
            padding: 10upx;
            z-index: 999;
        }
    }
</style>
```

#### 使用示例  

```html
<template>
    <view>
        <input-autocomplete placeholder="输入查询内容" :loadData="loadAutocompleteData" @selectItem="selectItem" />
    </view>
</template>

<script>
export default {
    data() {
        return {
            item: undefined
        }
    },
    methods: {
        loadAutocompleteData(value) {
            if (!value) {
                return Promise.resolve([])
            } else {
                return new Promise((resolve) => {
                    // 后端获取数据
                    // resolve([item1, item2...])
                })
            }
        },
        selectItem(item) {
            this.item = item
        }
    }
}
</script>
```

