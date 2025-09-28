<template>
<div class="img">
    <img src="https://cdn5.vectorstock.com/i/1000x1000/63/09/abstract-restaurant-logo-icon-vector-24016309.jpg" alt="">
</div>
<h1>Login</h1>

<div class="login">
    <input type="text" v-model="email" placeholder="Enter Email">
    <input type="text" v-model="password" placeholder="Enter Password">
    <button @click="login()">Login</button>
    <p>
        <router-link to="/sign-up">sign up</router-link>
    </p>

</div>
</template>

<script>
import axios from 'axios';
export default {

    name: "Login",
    data() {
        return {
            email: "",
            password: ""
        }
    },
    methods: {
        async login() {
            let result = await axios.get(`http://localhost:3000/user?email=${this.email}&password=${this.password}`)
        
               if(result.status==200 && result.data.length>0){
              
                localStorage.setItem("user-info",JSON.stringify(result.data[0]))
                this.$router.push({name:"Home"})
            }
              console.log(result);
            

        }
    },
        mounted() {
        let user=localStorage.getItem('user-info');
        if(user){
            this.$router.push({name:"Home"})
        }
    },
}
</script>

<style scoped>
h1 {
    text-align: center;
}

.img {
    margin-top: 100px;
    display: flex;
    justify-content: center;
    align-items: center;

}

img {
    border-radius: 50%;
    width: 200px;
    height: 160px;

}

.login {
    height: auto;
    width: auto;
}

.login input {
    width: 300px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
}

.login button {
    width: 320px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
    background-color: skyblue;
    color: white;

}

p {
    text-align: center;
}
</style>
