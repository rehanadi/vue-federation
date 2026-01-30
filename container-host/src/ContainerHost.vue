<template>
    <div class="host">
        <AppSideMenu class="menu"></AppSideMenu>
        <AppSearchBar></AppSearchBar>
        <AppContentView></AppContentView>
    </div>
</template>

<script>

import { defineComponent } from 'vue'; 

import AppSideMenu from 'SideMenuRemote/SideMenu';
import AppSearchBar from 'SearchBarRemote/SearchBar';
import AppContentView from 'ContentViewRemote/ContentView';

export default defineComponent({
    name: 'App',
    components: {
        AppSideMenu,
        AppSearchBar,
        AppContentView
    }
});

</script>

<style scoped>
    .host {
        display: grid;
        grid-template-columns: 200px auto;
        gap: 15px;
    }

    .menu {
        grid-row-start: 1;
        grid-row-end: 3;
        height: auto;
    }
</style>