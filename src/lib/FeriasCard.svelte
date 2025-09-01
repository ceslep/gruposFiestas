<script lang="ts">
  import Swal from 'sweetalert2';

  export let id: string;
  export let assignedTeachers: { teacher: string; category: string }[] = [];
  export let onTeacherAssigned: (detail: { teacher: string; category: string; targetCardId: string; sourceCardId?: string }) => void;

  const MAX_SECONDARY = 4;
  const MAX_PRIMARY = 1;
  const MAX_RURAL = 1;

  function handleDragOver(event: DragEvent) {
    event.preventDefault(); // Necessary to allow dropping
  }

  function handleDrop(event: DragEvent) {
    event.preventDefault();
    if (event.dataTransfer) {
      let teacherData: { teacher: string; category: string };
      try {
        teacherData = JSON.parse(event.dataTransfer.getData('text/plain'));
      } catch (e) {
        console.error("Invalid drag data format. Expected JSON.", e);
        return;
      }

      const sourceCardId = event.dataTransfer.getData('sourceCardId');

      const { teacher, category } = teacherData;

      // Validation logic
      const currentSecondary = assignedTeachers.filter(t => t.category === 'secundaria').length;
      const currentPrimary = assignedTeachers.filter(t => t.category === 'primaria').length;
      const currentRural = assignedTeachers.filter(t => t.category === 'rurales').length;

      let isValidDrop = true;
      let errorMessage = '';

      if (category === 'secundaria') {
        if (currentSecondary >= MAX_SECONDARY) {
          isValidDrop = false;
          errorMessage = `Máximo ${MAX_SECONDARY} docentes de secundaria por tarjeta.`;
        }
      } else if (category === 'primaria') {
        if (currentPrimary >= MAX_PRIMARY) {
          isValidDrop = false;
          errorMessage = `Máximo ${MAX_PRIMARY} docente de primaria por tarjeta.`;
        }
        // If a primary teacher is already assigned and it's a different teacher
        if (category === 'primaria' && currentPrimary > 0 && assignedTeachers.some(t => t.category === 'primaria' && t.teacher !== teacher)) {
          isValidDrop = false;
          errorMessage = `Solo se permite 1 docente de primaria por tarjeta.`;
        }
      } else if (category === 'rurales') {
        if (currentRural >= MAX_RURAL) {
          isValidDrop = false;
          errorMessage = `Máximo ${MAX_RURAL} docente rural por tarjeta.`;
        }
        // If a rural teacher is already assigned and it's a different teacher
        if (category === 'rurales' && currentRural > 0 && assignedTeachers.some(t => t.category === 'rurales' && t.teacher !== teacher)) {
          isValidDrop = false;
          errorMessage = `Solo se permite 1 docente rural por tarjeta.`;
        }
      }

      // Prevent adding the same teacher twice to the same card
      if (assignedTeachers.some(t => t.teacher === teacher)) {
        isValidDrop = false;
        errorMessage = `El docente ${teacher} ya está asignado a esta tarjeta.`;
      }

      if (isValidDrop) {
        onTeacherAssigned({ teacher, category, targetCardId: id, sourceCardId });
      } else {
        Swal.fire({ icon: 'error', title: 'Error', text: errorMessage });
      }
    }
  }

  function handleDragStart(event: DragEvent, teacher: string, category: string) {
    if (event.dataTransfer) {
      event.dataTransfer.setData('text/plain', JSON.stringify({ teacher, category }));
      event.dataTransfer.setData('sourceCardId', id);
    }
  }
</script>

<div
  class="bg-white rounded-lg shadow-md p-6 m-4 relative"
  on:dragover={handleDragOver}
  on:drop={handleDrop}
>
  <div class="absolute top-2 right-2 bg-blue-500 text-white rounded-full h-8 w-8 flex items-center justify-center text-sm font-bold">
    {assignedTeachers.length}
  </div>
  <h2 class="text-xl font-semibold text-gray-800 mb-4">Ferias y Exposiciones</h2>
  <p class="text-gray-600">Aquí puedes encontrar información sobre ferias y exposiciones.</p>
  {#each assignedTeachers as assignedTeacherItem (assignedTeacherItem.teacher)}
    <p
      class="mt-2 text-blue-600 cursor-grab"
      draggable="true"
      on:dragstart={(event) => handleDragStart(event, assignedTeacherItem.teacher, assignedTeacherItem.category)}
    >
      {assignedTeacherItem.teacher} ({assignedTeacherItem.category})
    </p>
  {/each}
</div>
