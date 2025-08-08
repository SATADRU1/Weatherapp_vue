<template>
  <div v-if="isLoading" class="flex items-center justify-center h-screen">
  <div class="animate-spin rounded-full h-12 w-12 border-t-2 border-b-2 border-white"></div>
</div>
<div v-else-if="error" class="text-white text-center p-8">
  <p class="text-xl mb-4">{{ error }}</p>
  <button 
    @click="$router.go(0)" 
    class="px-4 py-2 bg-weather-secondary rounded hover:bg-weather-primary transition-colors"
  >
    Retry
  </button>
</div>
<div v-else class="flex flex-col flex-1 items-center">
    <!-- Banner -->
    <div
      v-if="route.query.preview"
      class="text-white p-4 bg-weather-secondary w-full text-center"
    >
      <p>
        You are currently previewing this city, click the "+"
        icon to start tracking this city.
      </p>
    </div>
    <!-- Weather Overview -->
    <div class="flex flex-col items-center text-white py-12">
      <h1 class="text-4xl mb-2">{{ route.params.city }}</h1>
      <p class="text-sm mb-12">
        {{
          new Date(weatherData.currentTime).toLocaleDateString(
            "en-us",
            {
              weekday: "short",
              day: "2-digit",
              month: "long",
            }
          )
        }}
        {{
          new Date(weatherData.currentTime).toLocaleTimeString(
            "en-us",
            {
              timeStyle: "short",
            }
          )
        }}
      </p>
      <p class="text-8xl mb-8">
        {{ Math.round(weatherData.main.temp) }}&deg;C
      </p>
      <p>
        Feels like
        {{ Math.round(weatherData.main.feels_like) }}&deg;C
      </p>
      <p class="capitalize">
        {{ weatherData.weather[0].description }}
      </p>
      <img
        class="w-[150px] h-auto"
        :src="
          `http://openweathermap.org/img/wn/${weatherData.weather[0].icon}@2x.png`
        "
        alt=""
      />
    </div>

    <hr class="border-white border-opacity-10 border w-full" />

    <!-- Hourly Weather -->
    <div class="max-w-screen-md w-full py-12">
      <div class="mx-8 text-white">
        <h2 class="mb-4">Hourly Weather</h2>
        <div class="flex gap-10 overflow-x-scroll">
          <div
            v-for="hourData in weatherData.hourly"
            :key="hourData.dt"
            class="flex flex-col gap-4 items-center"
          >
            <p class="whitespace-nowrap text-md">
              {{
                new Date(
                  hourData.dt * 1000
                ).toLocaleTimeString("en-us", {
                  hour: "numeric",
                })
              }}
            </p>
            <img
              class="w-auto h-[50px] object-cover"
              :src="
                `https://openweathermap.org/img/wn/${hourData.weather[0].icon}@2x.png`
              "
              alt=""
            />
            <p class="text-xl">
              {{ Math.round(hourData.temp) }}&deg;C
            </p>
          </div>
        </div>
      </div>
    </div>

    <hr class="border-white border-opacity-10 border w-full" />

    <!-- Weekly Weather -->
    <div class="max-w-screen-md w-full py-12">
      <div class="mx-8 text-white">
        <h2 class="mb-4">7 Day Forecast</h2>
        <div
          v-for="day in weatherData.daily"
          :key="day.dt"
          class="flex items-center w-full py-2"
        >
          <p class="flex-1 text-lg">
            {{
              new Date(day.dt * 1000).toLocaleDateString(
                "en-us",
                {
                  weekday: "long",
                }
              )
            }}
          </p>
          <img
            class="w-[50px] h-[50px] object-cover"
            :src="
              `https://openweathermap.org/img/wn/${day.weather[0].icon}@2x.png`
            "
            alt=""
          />
          <div class="flex gap-4 flex-1 justify-end text-lg">
            <p>H: {{ Math.round(day.temp.max) }}&deg;</p>
            <p>L: {{ Math.round(day.temp.min) }}&deg;</p>
          </div>
        </div>
      </div>
    </div>

    <div
      class="flex items-center gap-2 py-12 text-white cursor-pointer duration-150 hover:text-red-500"
      @click="removeCity"
    >
      <i class="fa-solid fa-trash"></i>
      <p>Remove City</p>
    </div>
  </div>
</template>

<script setup>
import axios from "axios";
import { useRoute, useRouter } from "vue-router";
import { ref, onMounted } from "vue";

const route = useRoute();
const weatherData = ref(null);
const isLoading = ref(true);
const error = ref(null);
const getWeatherData = async () => {
  try {
    // Get current weather
    const currentWeather = await axios.get(
      `https://api.openweathermap.org/data/2.5/weather?lat=${route.query.lat}&lon=${route.query.lng}&units=metric&appid=25c781c7fe383e7269a8dbc623ad17db`
    );

    // Get 5-day forecast
    const forecast = await axios.get(
      `https://api.openweathermap.org/data/2.5/forecast?lat=${route.query.lat}&lon=${route.query.lng}&units=metric&appid=25c781c7fe383e7269a8dbc623ad17db`
    );

    // Process current weather
    const weatherData = currentWeather.data;
    weatherData.main.temp = weatherData.main.temp;
    weatherData.main.feels_like = weatherData.main.feels_like;
    
    // Process forecast data
    const dailyForecast = {};
    forecast.data.list.forEach(item => {
      const date = new Date(item.dt * 1000).toLocaleDateString();
      if (!dailyForecast[date]) {
        dailyForecast[date] = {
          dt: item.dt,
          temp: { max: -Infinity, min: Infinity },
          weather: [item.weather[0]]
        };
      }
      
      // Update max and min temps for the day
      if (item.main.temp_max > dailyForecast[date].temp.max) {
        dailyForecast[date].temp.max = item.main.temp_max;
      }
      if (item.main.temp_min < dailyForecast[date].temp.min) {
        dailyForecast[date].temp.min = item.main.temp_min;
      }
      
      // Update weather condition (use the condition from the middle of the day)
      const hours = new Date(item.dt * 1000).getHours();
      if (hours >= 12 && hours < 15) {
        dailyForecast[date].weather[0] = item.weather[0];
      }
    });
    
    // Convert to array and remove today's forecast
    weatherData.daily = Object.values(dailyForecast).slice(1, 6);
    
    // Get hourly forecast for today
    const today = new Date().toLocaleDateString();
    weatherData.hourly = forecast.data.list
      .filter(item => new Date(item.dt * 1000).toLocaleDateString() === today)
      .map(item => ({
        ...item,
        currentTime: item.dt * 1000,
        temp: item.main.temp
      }));
    
    // Set current time
    weatherData.currentTime = weatherData.dt * 1000;
    
    return weatherData;
  } catch (err) {
    console.error('Error fetching weather data:', err);
    return null;
  }
};
const router = useRouter();

onMounted(async () => {
  try {
    weatherData.value = await getWeatherData();
  } catch (err) {
    error.value = "Failed to fetch weather data. Please try again later.";
    console.error(err);
  } finally {
    isLoading.value = false;
  }
});
const removeCity = () => {
  const cities = JSON.parse(localStorage.getItem("savedCities"));
  const updatedCities = cities.filter(
    (city) => city.id !== route.query.id
  );
  localStorage.setItem(
    "savedCities",
    JSON.stringify(updatedCities)
  );
  router.push({
    name: "home",
  });
};
</script>
