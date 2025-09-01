<script lang="ts">
  import docentesData from '../docentes.json';
  import type { DocentesData } from '../types';

  const typedDocentesData: DocentesData = docentesData;

  export let assignedTeachers: string[] = [];
  export let onSelectTeacher: (detail: { teacher: string; category: string }) => void;

  let selectedTeacher: string = '';

  // Filtered list of teachers
  $: availableTeachers = typedDocentesData.grupos.secundaria.filter(
    (docente) => !assignedTeachers.includes(docente)
  );

  function handleSelectChange(event: Event) {
    selectedTeacher = (event.target as HTMLSelectElement).value;
    onSelectTeacher({ teacher: selectedTeacher, category: 'secundaria' });
    selectedTeacher = ''; // Reset the select to default option
  }
</script>

<div class="p-4">
  <label for="secondary-teacher-select" class="block text-lg font-medium text-gray-700">Selecciona un Docente de Secundaria:</label>
  <select
    id="secondary-teacher-select"
    class="mt-1 block w-full pl-3 pr-10 py-2 text-base border-gray-300 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm rounded-md"
    onchange={handleSelectChange}
    bind:value={selectedTeacher}
  >
    <option value="" disabled selected>-- Por favor, elige una opción --</option>
    {#each availableTeachers as docente}
      <option value={docente}>{docente}</option>
    {/each}
  </select>
</div>
