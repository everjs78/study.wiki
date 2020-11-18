### notification 을 위한 this.$notify interface 추가하기
    
     import Vue from 'vue';
     export type VNoti = Vue & {
       notify: (options: NotificationOptions | string) => void;
     };
     export type VueNoti = Vue & {
       $notify: any;
     };
### App.vue에서 app component에 $notify 설정
    <script lang="ts">
    import Vue from 'vue';
    import { VNoti, VueNoti } from '@/notify.ts';

    export default Vue.extend({
      name: 'App',
      created() {
        console.log('App created');
      },
      mounted() {
        const noty = this as VNoti;
        (this.$root as VueNoti).$notify = noty.notify;
      },
    });
    </script>