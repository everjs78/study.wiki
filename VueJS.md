# Vuejs(app) 에 global dialog를 추가하기
* [global confirm component](https://gist.github.com/eolant/ba0f8a5c9135d1a146e1db575276177d)
* [typescript 지원 예제 코드](https://codesandbox.io/embed/example-options-api-minimal-xt21i)
* this.$app에 
    <template>
      <v-app>
        <v-content>
          <h1 class="header">Nuxt TypeScript Starter</h1>
        </v-content>

        <confirm ref="confirm"></confirm>
      </v-app>
    </template>

    <script lang="ts">
    import Vue from "vue";
    import Confirm from "../components/Confirm.vue";

    type VConfirm = Vue & {
      open: (title: string, message: string, options: any) => Promise<boolean>;
    };

    type XVue = Vue & {
      $confirm: any;
    };

    export default Vue.extend({
      components: {
        Confirm
      },
      data: () => ({}),
      mounted() {
        const confirm = this.$refs.confirm as VConfirm;
        (this.$root as XVue).$confirm = confirm.open;
        (this.$root as XVue).$confirm("are you sure?");
      }
    });
    </script>
