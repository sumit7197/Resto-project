<template>
<div class="nav">
    <router-link to="/">Home</router-link>
    <router-link to="/add">Add Restorent</router-link>

    <div class="serch-bar">
        <input type="text" placeholder="search a Resturen" v-model="search">

        <button @click="searchResturent()">search</button>
    </div>

    <a @click="logout()" href="#">Logout</a>

</div>
<SearchResult :search="search" :result="result" />
</template>


<script>
import SearchResult from './Search.vue';
import axios from 'axios';
export default {
    name: "Header",
    components: { SearchResult },
    data() {
        return {
            search: '',
            result: []
        }
    },

    methods: {

        logout() {
            localStorage.clear();
            this.$router.push({ name: "Login" })
        },
        async searchResturent() {
            if (this.search.trim() === "") {
                this.result = [];
                return;
            }
            try {
                const res = await axios.get(`http://localhost:3000/resturent?q=${this.search}`);
                this.result = res.data;
            } catch (err) {
                console.error("Search error", err);
            }
        }
    },
}
</script>

<style scoped>
.nav {
    background: #1a1a1a;
    padding: 12px 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    box-shadow: 0 2px 6px;
}

.nav a {
    margin: 0 12px;
    color: #f2f2f2f2;
    padding: 14px 16px;
    font-size: 17px;
    text-decoration: none;
    font-weight: 500;
    transition: 0.3s;
}

.nav a:hover {

    color: #ffcc00;
    text-decoration: none;
}
</style>
