# What is Vueuse
vue에서 사용가능한 utility들을 모아둔 module. 제공해주는 기술이 엄청 많음

# What to do
Vueuse에서 제공하는 vue3용 geolocation을 사용하기로 함

# Setting

```
$ npm i @vueuse/core
```
# Example
```
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
    <h3>Geolocation</h3>
    <p v-if="error">Error: {{ error }}</p>
    <p v-else-if="locatedAt">Located at: {{ locatedAt }}</p>
    <p v-else>Locating...</p>
    <p>Latitude: {{ coords.latitude }}</p>
    <p>Longitude: {{ coords.longitude }}</p>
  </div>
</template>

<script>
import { useGeolocation } from '@vueuse/core';

const { coords, locatedAt, error } = useGeolocation();

export default {
  name: 'HelloWorld',
  props: {
    msg: String,
  },
  setup() {
    return { coords, locatedAt, error };
  },
};
</script>
```
<img width="416" alt="스크린샷 2023-06-28 오후 2 55 02" src="https://github.com/Minjae-vincent/teruterubozu/assets/74089849/7f3a93d3-2a78-4f01-8e7a-eac53608f241">





>REF: https://vueuse.org/core/useGeolocation/