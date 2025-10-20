<template>
	<main>
		<!-- create a form that allows users to add a restaurant to a list -->
		<form action="" @submit.prevent="addRestaurant">
			<div>
				<label for="restaurant-name">Restaurant Name</label>
				<input id="restaurant-name" type="text" v-model="newRestaurant.name" />
			</div>
			<div>
				<label for="restaurant-address">Restaurant Address</label>
				<input id="restaurant-address" type="text" v-model="newRestaurant.address" />
			</div>
			<div>
				<label for="restaurant-status">Restaurant Status</label>
				<select name="restaurant-status" id="restaurant-status" v-model="newRestaurant.status">
					<option v-for="status in RestaurantStatus" :value="status" :key="status">{{ status }}</option>
				</select>
			</div>

			<button type="submit">Add Restaurant</button>
		</form>
		<ul>
			<li v-for="restaurant in restaurantList" :key="restaurant.name">
			{{ restaurant.name }} - {{ restaurant.address  }} - {{ restaurant.status }}
			</li>
		</ul>
	</main>
</template>

<script setup lang="ts">
import { ref } from 'vue';

/**
* Restaurants
* 
* Name -string
* Address-string
* Status - string ( "Want to Try" | 'Must Try' ...)
* Dishes -array of Dish objects
* 
*/

enum RestaurantStatus {
    WantToTry = 'Want to Try',
    Recommend = 'Recommend',
    DoNotRecommend = 'Do not Recommend',
    MustTry = 'Must Try'
}

interface Restaurant {
	name: string,
	address?: string,
	status?: RestaurantStatus,
}
const restaurantList = ref<Restaurant[]>([]);  //de fined type of data in list

const newRestaurant = ref<Restaurant>({
	name: '',
	address: '',
	status: RestaurantStatus.Recommend
})

function addRestaurant() {
	restaurantList.value.push({
		name: newRestaurant.value.name,
		address: newRestaurant.value.address || '',
		status: (newRestaurant.value.status as RestaurantStatus) || RestaurantStatus.Recommend,
	});
	// reset form
	newRestaurant.value = {
		name: '',
		address: '',
		status: RestaurantStatus.Recommend
	}
}



</script>