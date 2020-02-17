* mdi icon, font 제공 
* named slot을 사용해야 하는 경우 <template v-slot> 사용
    * https://kr.vuejs.org/v2/guide/components-slots.html
* v-list-item에서 route 사용
    * <v-list-item :to="item.routeAttrs.to" @click.prevent="$emit('closeMenu')">