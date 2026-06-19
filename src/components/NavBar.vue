<template>
  <nav class="navbar navbar-expand-md navbar-dark bg-dark mb-4">
    <a class="navbar-brand" href="#">Axolotl</a>
    <div class="collapse navbar-collapse" id="navbarSupportedContent">
      <ul class="navbar-nav me-auto">
        <li class="nav-item dropdown">
          <a
            class="nav-link dropdown-toggle"
            href="#"
            id="navbarDropdown"
            role="button"
            data-bs-toggle="dropdown"
            aria-haspopup="true"
            aria-expanded="false"
          >
            Boards
          </a>
          <div class="dropdown-menu" aria-labelledby="navbarDropdown">
            <a
              v-for="item in boards"
              :key="item.ID"
              class="dropdown-item"
              href="#"
            >
              {{ item.NAME }}
            </a>
          </div>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'NavBar',
  props: {
    boards: {
      type: Array,
      required: true,
    },
  },
}
</script>