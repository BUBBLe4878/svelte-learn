<script lang="ts">
  interface todo {
    id: number;
    text: string;
  }

  let todos: todo[] = [
    { id: 1, text: "learn svelte" },
    { id: 2, text: "build a hcakclub project" },
  ];

  let newTodoText: string = "";

  function addTodo(event: Event) {
    console.log(event);
    console.log(newTodoText);
    event.preventDefault();
    if (!newTodoText.trim) {
      return;
    }

    todos = [
      ...todos,
      {
        id: Date.now(),
        text: newTodoText,
      },
    ];
    newTodoText = "";
  }

  function delTodo(id: number) {
    todos = todos.filter((todo) => todo.id !== id);
    return todos;
  }
</script>

<form class="mb-3" onsubmit={addTodo}>
  <input
    type="text"
    bind:value={newTodoText}
    placeholder="add a new to do"
    aria-label="New Todo"
    class="px-4 py-2 border-2 border-gray-200 rounded-lg focus:outline-none focus:border-blue-500 transition-colors duration-200 placeholder-gray-500"
  />
</form>
