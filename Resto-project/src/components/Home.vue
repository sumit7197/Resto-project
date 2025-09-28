<script>
import Fotter from '@/Fotter.vue';
import Header from './Header.vue';
import axios from 'axios';

export default {
    name: "Home",
    components: { Header,Fotter, },
    data() {
        return {
            name: "",
            resturent: []
        }
    },
    async mounted() {
        this.loadData();

    },
    methods: {
        async deleteResto(id) {
            let result = await axios.delete('http://localhost:3000/resturent/' + id);
            console.log(result);
            if (result.status == 200) {
                this.loadData()
            }

        },
        async loadData() {
            let user = localStorage.getItem('user-info');
            this.name = JSON.parse(user).name
            if (!user) {
                this.$router.push({ name: "signup" })
            }
            let result = await axios.get("http://localhost:3000/resturent");

            this.resturent = result.data;
        }

    },
}
</script>

<template>

<Header />


<h1>Hello <span> {{ name }} </span> , welcome to the Dashboard</h1>
<table border="1">
    <th>Id</th>
    <th>Name</th>
    <th>Contact</th>
    <th>Address</th>
    <th>Action</th>
    
    <tr v-for="item in resturent" :key="item.id">
        <td>{{ item.id }}</td>
        <td>{{ item.name }}</td>
        <td>{{ item.contact }}</td>
        <td>{{ item.Address }}</td>
        <td>
            <router-link class="update" :to="'/update/'+item.id">Update</router-link>
            <button @click="deleteResto(item.id)">Delete</button>
        </td>

    </tr>
</table>
<Fotter />
</template>

<style scoped>
h1 {
    text-align: center;
    margin: 30px;
    font-size: 28px;
    font-weight: bold;
    color: #333;
    letter-spacing: 1px;
    text-transform: capitalize;
}
h1 span{
    color: #007BFF;
}

table{
    width: 90%;
    margin: 20px auto;
    border-collapse: collapse;
    background: #ffffff;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
th{
    background: #007BFF;
    color: white;
    padding: 14px 16px;
    text-align: left;
    text-transform: uppercase;
    font-size: 14px;
    letter-spacing: 0.5px;
}

td {
    padding: 12px 16px;
    border-bottom: 1px solid #ddd;
    width: 160px;
    height: 40px;
}
.update{
    background-color: #007BFF;
    color: white;
    border: none;
    padding: 6px 12px;
    border-radius: 5px;
    cursor: pointer;
}
.update:hover{
    background: #0056b3;
}
tr.nth-child{
    background-color: #f1f7ff;
    transition: 0.3s;
}
button{
background: #dc3545;
color: white;
border: none;
border-radius: 5px;
padding: 6px 12px;
cursor: pointer;
}
button:hover{
    background: #a71d2a;
}

</style>
