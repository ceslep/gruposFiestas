<script lang="ts">
  export let teachers: { teacher: string; category: string }[];

  function handleDragStart(event: DragEvent, teacher: string, category: string) {
    if (event.dataTransfer) {
      event.dataTransfer.setData('text/plain', JSON.stringify({ teacher, category }));
    }
  }
</script>

<div class="p-4 bg-gray-100 rounded-lg shadow-inner mt-4">
  <h3 class="text-lg font-semibold mb-2">Docentes Seleccionados:</h3>
  {#if teachers.length === 0}
    <p class="text-gray-600">Ningún docente seleccionado aún.</p>
  {:else}
    <ul class="list-disc pl-5">
      {#each teachers as teacherItem (teacherItem.teacher)}
        <li
          draggable="true"
          on:dragstart={(event) => handleDragStart(event, teacherItem.teacher, teacherItem.category)}
          class="bg-white p-2 mb-2 rounded-md shadow-sm cursor-grab"
        >
          {teacherItem.teacher} ({teacherItem.category})
        </li>
      {/each}
    </ul>
  {/if}
</div>
