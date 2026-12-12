<script setup>
import dayjs from "dayjs";

defineProps({
	animal: Object,
});

function arrivalText(intakeDate) {
	const arrived = dayjs(intakeDate);
	return `Arrived ${arrived.format("MMM D, YYYY")} (${dayjs().diff(arrived, "day")} days ago)`;
}
// TODO 3: Declare the toggle event with defineEmits().
</script>

<template>
	<!-- TODO 2: Build one animal's card. See README.md for the markup. -->
	<article class="animal-card"></article>
</template>
