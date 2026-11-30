<template>
 <Header title="hellytitle"/>
 <MessageComponent title="helly" message="hi my friend"/>
</template>

<script>
import Header from './components/Header.vue';
import MessageComponent from './components/MessageComponent.vue';

export default {
  name: 'App',
  components: {
    Header,
    MessageComponent
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
margin: 0px;
padding: 0px;
}
</style>
