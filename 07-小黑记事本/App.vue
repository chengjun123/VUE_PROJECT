<template>
  <!-- 主体区域 -->
  <section id="app">
    <TodoHeader @addInfo="addList"></TodoHeader>
    <TodoMain :list="list" @subInfo="subInfo1"></TodoMain>
    <TodoFooter :list = "list" @clearAll1="clearAll"></TodoFooter>
  </section>
</template>

<script>
import TodoHeader from "./components/TodoHeader.vue";
import TodoMain from "./components/TodoMain.vue";
import TodoFooter from "./components/TodoFooter.vue";


export default {
  data() {
    return {
      list: JSON.parse(localStorage.getItem('list')) || [
        {id: 1, name: '打篮球'},
        {id:2,name:'看电影'},

      ]
    }
  },
  methods:{
    addList(newValue){
      console.log(newValue)
      this.list.unshift({id:this.list.length + 1,name: newValue})
    },
    subInfo1(id){
      console.log(id)
      this.list = this.list.filter(item => item.id !== id)
    },
    clearAll(){
      this.list = []
    }
  },
  watch:{
    list: {
      deep: true,
      handler(newValue){
        localStorage.setItem('list',JSON.stringify(newValue))
      }
    }
  },
  components: {
    TodoHeader,
    TodoMain,
    TodoFooter
  }
}
</script>

<style>

</style>
