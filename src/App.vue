<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
import { reactive, computed, ref } from 'vue';

const input_note = ref();

const todolist = reactive([
  {
    id: 0,
    namenote: "CPU Core i9 12900K"
  }, 
  {
    id: 1,
    namenote: "CPU Core i5 10900K"
  }]);


const btn_add = () => {
  todolist.push({id: todolist.length + 1, namenote: input_note})
};

</script>

<template>
  <div>
    <input type="text"  v-model="input_note" placeholder="Vui lòng nhập những gì bạn cần notes"></input>
    <button @click="btn_add">Thêm</button>
  </div>
  <br></br>
  <div>
    <ul>
      <template v-for="(item,index) in todolist" :key="todolist.id">
        <li>{{index}}. {{item.namenote}}<button> Xóa </button></li>
      </template>
      
    </ul>
  </div>


  <!-- <RouterView /> -->
</template>

<style scoped>
div {
  padding: 15px;
}

</style>
