<template>
    <header>
        <h1>vm</h1>
        <nav>
            <a href="">Home</a>
            <a href="">About</a>
            <a href="">Skills</a>
            <a href="">Service</a>
            <a href="">Contact</a>
        </nav>
        <button> let's talk</button>
    </header>
</template>
<script lang="ts" setup>
</script>
<style scoped>
 header{
    background-color: black;
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    padding: 1rem;
    position: sticky;
    top: 0;
 }
 header h1{
    color: rgb(197, 193, 193);
    background-color: rgb(48, 46, 46);
    border:  1px solid rgb(87, 84, 84);
    padding: 0.3rem;
    border-radius: 50rem;
 }
 header nav{
    background-color: rgb(7, 7, 7);
    border: 2px solid rgb(29, 28, 28) ;
    padding: 1rem;
    display: flex;
    align-items: center;
    border-radius: 10rem;
    gap: 3.4rem;
 }
 header nav a{
    color: rgb(201, 201, 201);
    font-weight: bold;
 }
 header nav a:hover{
    color: white;
    border-bottom: 2px solid white;
 }
 header button {
    border: 2px solid rgb(29, 28, 28) ;
    background: none;
    padding: 0.8rem;
    border-radius: 0.8rem;
    color: rgb(165, 162, 162);
 }
 header button:hover{
    background-color: rgb(29, 28, 28);
    border: 2px solid rgb(165, 162, 162);
    color: rgb(209, 206, 206);
 }
</style>