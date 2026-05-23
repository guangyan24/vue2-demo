<template>
    <div style="color: red;">
        666{{ name }}-total:{{ total }}
        <div>sum:{{ sum() }}</div>
        <span @click="changeName" style="cursor: pointer;">{{ sum() }}</span>
    </div>
</template>
<script>
export default {
    data() {
        return {
            name: '测试666666',
            arr: [undefined, 2, 3, undefined, 2]
        }
    },
    computed: {
        total() {
            return this.arr.reduce((a, b) => {
                return a + (b || 0)
            }, 0)
        }
    },
    watch: {
        name: {
            immediate: true,
            handler(newVal, oldval) {
                console.log('------- name --------newVal', newVal)
                console.log('------- name --------oldval', oldval)
            }
        }
    },
    create() { },
    mounted() {
        console.log('------- mounted --------')
    },
    methods: {
        changeName() {
            debugger
            this.name = '测试1'
        },
        sum() {
            debugger
            return this.arr.reduce((a, b) => a + (b || 0), 0)
        }
    },
    components: {

    }
}
</script>
<style scoped></style>