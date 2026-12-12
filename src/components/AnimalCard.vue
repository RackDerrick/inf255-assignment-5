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
	<article class="animal-card" :class="{ adopted: animal.adopted }">
		<h3>{{ animal.name }}</h3>
		<p>{{ animal.species }}, {{ animal.age }} years old</p>
		<p>{{ arrivalText(animal.intakeDate) }}</p>
		<p>{{ animal.adopted ? "Adopted" : "Available" }}</p>
		<button type="button">{{ animal.adopted ? "Return" : "Adopt" }}</button>
	</article>
</template>
