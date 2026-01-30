<template>
  <div>
    <AppSideMenu />
    <router-view />
  </div>
</template>

<script>

import { defineComponent } from 'vue'; 

import AppSideMenu from 'SideMenuRemote/SideMenu';

export default defineComponent({
    name: 'App',
    components: {
        AppSideMenu,
    }
});

</script>
