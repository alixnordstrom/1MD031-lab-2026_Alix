<template>
        <div class="burgare" >
            <h2> {{ burger.name }} </h2>
            <img 
                :src="burger.img" 
                :alt="burger.name"
                style="width: 250px; height: 250px; object-fit: cover;"
                >
            <p>{{ burger.kCal }} kcal</p>
            
            <h4 class="Allergener">Allergener</h4>
            <ul class="Allergener">
                <li v-if ="burger.gluten">Innehåller gluten</li>
                <li v-if="burger.lactose">Innehåller laktos</li>
            </ul>
            <button type="button" v-on:click="decreaseAmount">-</button>
            <span> Antal: {{ amountOrdered }} </span>
            <button type="button" v-on:click="increaseAmount">+</button>
        </div>
</template>

<script>
export default {
  name: 'OneBurger',
  emits: ['orderedBurger'],
  props: {
    burger: Object
  },
  data: function () {
  return {
    amountOrdered: 0,
    };
  },
  methods: {
    increaseAmount: function() {
        this.amountOrdered += 1;
        this.$emit('orderedBurger', {
        name: this.burger.name, 
        amount: this.amountOrdered 
        });
    },
    decreaseAmount: function () {
        if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', {
        name: this.burger.name, 
        amount: this.amountOrdered 
        });
        }
    }
    }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.burgare {  /* punkten betyder att css-regeln gäller alla element med class= "burgare" */
    background-color: rgb(255, 244, 251);
    padding: 20px;
    border-radius: 15px; /* Gör rutans hörn rundade. */
    border: 5px solid #ff82b6;
}

.burgare img {  /* Centrera bilderna */
    display: block;
    margin: 0 auto;
    padding-top: 20px;
}

.burgare h2 {  /* Centrera bilderna */
    display: block;
    margin: 0 auto;
    text-align: center;
    text-decoration: underline;
}

</style>