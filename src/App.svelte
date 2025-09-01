<script lang="ts">
  import Navbar from './lib/Navbar.svelte'
  import SecondaryTeachers from './lib/SecondaryTeachers.svelte'
  import PrimaryTeachers from './lib/PrimaryTeachers.svelte'
  import RuralTeachers from './lib/RuralTeachers.svelte'
  import DeportivasCard from './lib/DeportivasCard.svelte'
  import CulturalesCard from './lib/CulturalesCard.svelte'
  import ProtocolariasCard from './lib/ProtocolariasCard.svelte'
  import FeriasCard from './lib/FeriasCard.svelte'
  import SelectedTeachersList from './lib/SelectedTeachersList.svelte'

  let selectedTeachers: { teacher: string; category: string }[] = [];

  // State to manage which teacher is assigned to which card
  let cardAssignments: { [cardId: string]: { teacher: string; category: string }[] } = {
    deportivas: [],
    culturales: [],
    protocolarias: [],
    ferias: [],
  };

  // Derived state for all assigned teacher names (from cardAssignments only)
  $: allAssignedTeacherNames = Object.values(cardAssignments).flat().map(t => t.teacher);

  function handleSelectTeacher(detail: { teacher: string; category: string }) {
    const { teacher, category } = detail;
    // Add to list if not already present and not assigned to any card
    if (
      !selectedTeachers.some(t => t.teacher === teacher) &&
      !allAssignedTeacherNames.includes(teacher)
    ) {
      selectedTeachers = [...selectedTeachers, { teacher, category }];
    }
  }

  function handleTeacherAssigned(detail: { teacher: string; category: string; targetCardId: string; sourceCardId?: string }) {
    const { teacher, category, targetCardId, sourceCardId } = detail;

    // Remove from previous card if moved from another card
    if (sourceCardId) {
      cardAssignments = {
        ...cardAssignments,
        [sourceCardId]: cardAssignments[sourceCardId].filter(t => t.teacher !== teacher),
      };
    }

    // If the teacher came from the SelectedTeachersList (not from another card)
    if (!sourceCardId) {
      selectedTeachers = selectedTeachers.filter(t => t.teacher !== teacher);
    }

    // Assign to the target card
    cardAssignments = {
      ...cardAssignments,
      [targetCardId]: [...cardAssignments[targetCardId], { teacher, category }],
    };
  }
</script>

<main>
  <Navbar />

  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 p-4">
    <SecondaryTeachers onSelectTeacher={handleSelectTeacher} assignedTeachers={allAssignedTeacherNames} />
    <PrimaryTeachers onSelectTeacher={handleSelectTeacher} assignedTeachers={allAssignedTeacherNames} />
    <RuralTeachers onSelectTeacher={handleSelectTeacher} assignedTeachers={allAssignedTeacherNames} />
  </div>

  <SelectedTeachersList teachers={selectedTeachers} />

  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 p-4">
    <DeportivasCard id="deportivas" assignedTeachers={cardAssignments.deportivas} onTeacherAssigned={handleTeacherAssigned} />
    <CulturalesCard id="culturales" assignedTeachers={cardAssignments.culturales} onTeacherAssigned={handleTeacherAssigned} />
    <ProtocolariasCard id="protocolarias" assignedTeachers={cardAssignments.protocolarias} onTeacherAssigned={handleTeacherAssigned} />
    <FeriasCard id="ferias" assignedTeachers={cardAssignments.ferias} onTeacherAssigned={handleTeacherAssigned} />
  </div>
</main>

<style>

</style>

