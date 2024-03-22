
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
import WpFilePicker from "@/components/wp/WpFilePicker.vue";
import WpMediaRender from "@/components/wp/WpMediaRender.vue";

export default {
  components : {WpFilePicker,WpMediaRender},
...
```

## Props

| Name               | Type     | Description                                                |
|--------------------|----------|------------------------------------------------------------|
| `allowed_media_type` | String   | Specifies the allowed media types for the component. It can be one of the following: `image`, `audio`, or `video`. |
| `v-model`            | Any      | Represents the model value used by the component. This prop allows using `v-model` directive to bind data to the component. |
