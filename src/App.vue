<template>
  <div>
    <NavBar :boards="boards" />
    <KanbanBoard />
  </div>
</template>

<script>
import axios from 'axios'
import NavBar from './components/NavBar.vue'
import KanbanBoard from './components/KanbanBoard.vue'

export default {
  name: 'App',
  components: {
    NavBar,
    KanbanBoard,
  },
  data() {
    return {
      boards: [],
    }
  },
  mounted() {
    axios
      .get('http://localhost:51337/')
      .then((response) => {
        this.boards = response.data
        console.log(response.data)
      })
      .catch((error) => {
        console.log(error)
      })
  },
}
</script>