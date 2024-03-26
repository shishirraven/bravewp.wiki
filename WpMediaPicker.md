
![image](https://github.com/shishirraven/bravewp/assets/4470383/6743d20a-ff21-4d6e-8ab7-3ec76cd3aeea)


WpMediaPicker opens a "Media Picker Dialog" where you can upload or Select and Image or other Media in a Dialog box. 


On Template 
```
    <WpMediaRender :mediaId="value" :key="value" ></WpMediaRender>
    <WpFilePicker allowed_media_type="image" v-model="value"></WpFilePicker>
```

On Script. 

```
<script>
import {WpFilePicker,WpMediaRender} from "bravevue";

export default {
  components : {WpFilePicker,WpMediaRender},
...
```

## Props

| Name               | Type     | Description                                                |
|--------------------|----------|------------------------------------------------------------|
| `allowed_media_type` | String   | Specifies the allowed media types for the component. It can be one of the following: `image`, `audio`, or `video`. |
| `v-model`            | Any      | Represents the model value used by the component. This prop allows using `v-model` directive to bind data to the component. |


## Adding your own styling using Slots 

Example. 

```
    <WpFilePicker allowed_media_type="image" v-model="value" v-slot="{show}">
      <!-- tailwind button -->
      <button @click="show()" class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
        Upload Me now
      </button>
    </WpFilePicker>
```

Example 2 - Clickable preview with Style Classes. 

![image](https://github.com/shishirraven/bravewp/assets/4470383/735858bf-a423-49b3-8105-8924f07ba0b1)

```

      <WpFilePicker
        allowed_media_type="image"
        v-model="value"
        v-slot="{ show }"
      >
        <!-- tailwind button -->
        <div class="flex m-5 gap-3">
          <WpMediaRender
            @click="show()"
            v-if="value && value.id"
            class="w-12 border cursor-pointer border-white"
            :mediaId="value.id"
            :key="value"
          ></WpMediaRender>
          <button
            @click="show()"
            class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded cursor-pointer"
          >
            Select Media
          </button>
        </div>
      </WpFilePicker>
```
