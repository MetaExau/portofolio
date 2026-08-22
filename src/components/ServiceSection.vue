<script setup lang="ts"></script>
<template>
    <section class="ser">
        <div class="t">
            <h1>Services</h1>
            <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit.</p>
        
        </div>
        <div class="dart">
            <div class="card">
                <h2>UI/UX Website Design</h2>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Officia quibusdam unde quisquam neque dolores! Sed obcaecati eos soluta. Dolor labore excepturi fugit aliquid dolores</p>
                <button>moderm layou</button>
                <button>moderm layou</button>
            </div>
            <div class="card">
                <h2>UI/UX Website Design</h2>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Officia quibusdam unde quisquam neque dolores! Sed obcaecati eos soluta. Dolor labore excepturi fugit aliquid dolores</p>
                <button>moderm layou</button>
                <button>moderm layou</button>
            </div>
            <div class="card">
                <h2>UI/UX Website Design</h2>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Officia quibusdam unde quisquam neque dolores! Sed obcaecati eos soluta. Dolor labore excepturi fugit aliquid dolores</p>
                <button>moderm layou</button>
                <button>moderm layou</button>
            </div>
            <div class="card">
                <h2>UI/UX Website Design</h2>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Officia quibusdam unde quisquam neque dolores! Sed obcaecati eos soluta. Dolor labore excepturi fugit aliquid dolores</p>
                <button>moderm layou</button>
                <button>moderm layou</button>
            </div>
        </div>
    </section>
</template>
<style scoped>
.ser{
    background-color: black;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    gap: 3rem;
    padding: 4rem;
}
.ser .t{
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    gap: 1rem;
}
.ser .t p{
    color: white;
    font-weight: bold;
}
.ser h1{
    color: rgb(172, 171, 171);
    font-weight: bold;
    font-size: 3rem;
}
.ser .dart{
    display: flex;
    gap: 2rem;
    justify-content: center;
    align-items: center;
}
.ser .dart .card{
    display: flex;
    flex-direction: column;
    border: 2px solid rgb(12, 12, 12);
    border-radius: 2rem;
    gap: 1rem;
    padding: 0.8rem;
}
.ser .dart .card h2{
    width: 13rem;
    color: rgb(224, 221, 221);
}
.ser .dart .card p{
    color: rgb(143, 141, 141);
}
.ser .dart .card button{
    border: none;
    background-color: rgb(10, 10, 10);
    padding: 1rem;
    border-radius: 1rem;
    color: rgb(143, 141, 141);

}
.ser .dart .card:hover{
    border: 2px solid rgb(32, 32, 32);
}
</style>