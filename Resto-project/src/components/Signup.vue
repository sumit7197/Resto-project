<script>
import axios from 'axios';
export default {
    name: 'Sign up',
    data(){
        return{
            name:'',
            email:'',
            password:''
        }
    },
    methods: {
       async signup(){
           let result= await axios.post("http://localhost:3000/user",{
                email:this.email,
                password:this.password,
                name:this.name,
           });
            console.warn(result);
            if(result.status==201){
              
                localStorage.setItem("user-info",JSON.stringify(result.data))
                this.$router.push({name:"Home"})
            }
            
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

<template>
<div class="img">
    <img src="https://cdn5.vectorstock.com/i/1000x1000/63/09/abstract-restaurant-logo-icon-vector-24016309.jpg" alt="">
</div>
<h1>Sign up</h1>

<div class="register">
    <input type="text" v-model="name" placeholder="Enter name">
    <input type="text" v-model="email" placeholder="Enter Email">
    <input type="text" v-model="password" placeholder="Enter Password">
    <button @click="signup()">sign up</button>
    <p>
        <router-link to="/login" >Login</router-link>
    </p>

</div>
</template>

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

.register {
    height: auto;
    width: auto;
}

.register input {
    width: 300px;
    height: 40px;
    padding-left: 20px;
    display: block;
    margin-bottom: 30px;
    margin-right: auto;
    margin-left: auto;
    border: 1px solid skyblue;
}

.register button {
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
p{
    text-align: center;
}
</style>
