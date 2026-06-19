<template>
  <table class="kanban-board">
    <thead>
      <tr>
        <th class="kanban-board-header" scope="col">Personal</th>
        <th class="kanban-board-header" scope="col">Questions</th>
        <th class="kanban-board-header" scope="col">Notes</th>
        <th class="kanban-board-header" scope="col">Backlog</th>
        <th class="kanban-board-header" scope="col">To-do</th>
        <th class="kanban-board-header" scope="col">In progress</th>
        <th class="kanban-board-header" scope="col">Done</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="kanban-board-column">How to async function</td>
        <td class="kanban-board-column"></td>
        <td class="kanban-board-column">
          LEARN HTML<br />
          LEARN HTML<br />
          LEARN HTML<br />
          LEARN HTML<br />
        </td>
        <td class="kanban-board-column">LEARN CSS</td>
        <td class="kanban-board-column">NOTHING BUT TO LEARN</td>
        <td class="kanban-board-column">NOTHING</td>
        <td class="kanban-board-column">WITH NOTHING</td>
      </tr>
    </tbody>
  </table>
</template>

<script>
export default {
  name: 'KanbanBoard',
}
</script>