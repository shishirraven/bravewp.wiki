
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