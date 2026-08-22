<script  setup lang="ts">
</script>
<template>
    <section class="hero">
        <div class="coll">
            <span>I am Meta Exaucée</span>
            <div class="l">
                <h1>Front-End</h1>
                <h1>Developper & Designer</h1>
            </div>
            <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quo aliquid assumenda ullam eveniet neque itaque facere omnis rerum sit. Atque voluptatem id eos labore suscipit quos veritatis! Provident, odit maxime.</p>
            
            <button>
                Download CV
            </button>
        </div>
        <i>m.e</i>
        
    </section>
</template>
<style scoped>
    .hero{
        display: flex;
        justify-content: first baseline;
        background-color: black;

        padding: 4rem;
        gap: 7rem;
        border-bottom: 2px solid rgb(12, 12, 12);
    }
    .hero .coll{
        width: 30rem;
        display: flex;
        gap: 2rem;
        flex-direction: column;
    }
    .hero .coll h1{
        color: white;
        font-weight: bold;
        font-size: 3rem;
    }
    .hero .coll p{
        color: rgb(97, 96, 96);
    }
    .hero .coll span{
        color: rgb(97, 96, 96);
    }
    .hero .coll button{
        background: none;
        border: 2px solid rgb(97, 96, 96);
        width: 8rem;
        padding: 1em;
        color: white;
        border-radius: 10px;
        
    }
    
    .hero i{
        font-size: 20rem;
        color: white;
        font-style: italic;
    }

</style>