

<template>
        <header>
            <h1><span id="namn">Välkommen till LIXBURGERS</span></h1>
            <h6 id = "slogan"> Uppsalas bästa burgare 10onde året i rad!</h6>
        </header>
   <main>
        <section class="meny">
        <h2>Vilken burgare är du sugen på idag?</h2>
        <Burger 
        v-for="burger in burgers" 
        :key="burger.name" 
        :burger="burger"
        v-on:orderedBurger="addToOrder($event)" />
        </section>

        <section id="Kontakt">
            <h3 id="leverans"> Fyll i leveransdetaljer </h3>
    <form class="form">
    <p>
        <label for="fullname">Ditt fulla namn</label><br>
        <input 
        type="text" 
        id="fullname" 
        v-model="fullName" 
        required="required" 
        placeholder="För- och efternamn">
    </p>
    <p>
        <label for="email">Email</label><br>
        <input type="text" id="email" v-model="email" placeholder="Email adress">
    </p>
 <!--   <p>
        <label for="street">Gata</label><br>
        <input type="street" id="street" v-model="street" required="required" placeholder="Gatu-adress">
    </p> -->
<!-- <p>
        <label for="house">Hus</label><br>
        <input type="house" id="house" v-model="house" required="required" placeholder="Husnummer"> */
    </p> -->
    <p>
   <label for="payment">Betalningsmetoder</label> </p>
   <select id="payment" v-model="payment">
       <option>Apple Pay</option>
       <option>Kort</option>
       <option>Klarna</option>
       <option>Swish</option>
   </select>
    <p><label for="gender"> Vad är ditt kön? </label></p>
        <input type="radio" id="female" v-model="gender" value="female">
        <label for="female">Kvinna</label><br>

        <input type="radio" id="male" v-model="gender" value="male">
        <label for="male">Man</label><br>

        <input type="radio" id="other" v-model="gender" value="none" checked>
        <label for="other">Vill inte ange</label>
    </form>
    <h3 id="headerLeverans"> Välj vart din order ska levereras på kartan! </h3>
    <div class="map-scroll">
        <div id="map" v-on:click="setLocation">
            <span
                class="map-marker"
                :style="{left: location.x + 'px',top: location.y + 'px'}"
                >T</span>
        </div>
    </div>
    <p>
    <button id="knapp" type="button" v-on:click="logTheOrder"> 
        <img src="/img/pink_check.webp" width="25" alt="Check">
        BESTÄLL
    </button>
    </p>
        </section>
    </main>
    <hr> <!-- To separate the footer from the rest of the website -->
    <footer>
        &copy; 2026 LIXBURGERS
    </footer>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

 function MenuItem(name, imgURL, kCal, containsGluten, containsLactose) {
  this.name = name;
  this.imgURL = imgURL;
  this.kCal = kCal;
  this.containsGluten = containsGluten;
  this.containsLactose = containsLactose;
}
/*
const burgers = [
    new MenuItem("Donutburgaren", "/img/Burgare_1.jpeg", 472, true, true),
    new MenuItem("Sockervaddsburgaren", "/img/Burgare_2.webp", 553, true, true),
    new MenuItem("Tropiska burgaren", "/img/Burgare_3.jpg", 507, true, true)
];

console.log(burgers); */

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
        burgers: menu,
        fullName: "",
        email: "",
        payment: "Swish",
        gender: "none",
        orderedBurgers: {},
        location: { x: 0, y: 0 }, 
        hasLocation: false

    };
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    setLocation: function(event) {
        const map = event.currentTarget.getBoundingClientRect();

        this.location.x = event.clientX - map.left;
        this.location.y = event.clientY - map.top;
        this.hasLocation = true;
},
    addOrder: function (event) {
      const map = event.currentTarget.getBoundingClientRect();
    },

    logTheOrder: function () {
        if (!this.fullName || !this.email) {
            alert("Du måste fylla i dina kontaktuppgifter!");
                return;
        }

        if (!this.hasLocation) {
            alert("Du måste välja en plats på kartan för att beställa!");
                return;
        }

        if (!Object.values(this.orderedBurgers).some(amount => amount > 0)) {
            alert("Du måste välja minst en burgare!");
            return;
              }

    console.log({
        orderedBurgers: this.orderedBurgers,
        fullName: this.fullName,
        email: this.email,
        payment: this.payment,
        gender: this.gender
    });
              socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: this.location.x - 10, y: this.location.y - 10},
                                customer: {
                                        fullName: this.fullName,
                                        email: this.email,
                                        gender: this.gender,
                                        payment: this.payment
                                },
                                orderItems: this.orderedBurgers 
                              });
                              alert("Tack för din beställning hos LIXBURGERS!");
                                },                           
  addToOrder: function (event) {
  this.orderedBurgers[event.name] = event.amount;
     }
    }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Fredoka:wght@400;700&display=swap');

body {
    font-family: 'Fredoka', sans-serif;
    font-size: 13pt;
    background-color: #fff5f9;
    color: #333333;
}

header {
    background-color: #ffb6d5;
    padding: 40px;
    text-align: center;
}

p {
    color: rgb(0, 0, 0);
}

h1 {
    font-family: 'Agbalumo';
    font-size: 36pt;
    border-radius: 30px;
    padding: 2px 2px;
    background-color: #fff5f9;
    }

main, footer, nav ul {
    max-width: 1400rem;
    padding: 20px;
    border-radius: 15px; /* Gör rutans hörn rundade. */
    margin: 0 auto 0 auto;
}
main {
    background-color: rgb(255, 193, 246);
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
    background-image: linear-gradient(#ffffffc9, #ffffff36), url("../img/pink_truck.jpeg");
    background-size: cover;
    background-position: center 35%;
    overflow: hidden;
    height: 200px;
}

header h1 {
    width:40rem;
    margin: 0 auto;
    text-align: center;
}

nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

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
    text-decoration: underline;
}

#namn {
    color: #b80068;
    text-transform: uppercase;
}

#leverans {
    text-align: center;
    color: #000000;
}

#slogan {
    color: deeppink;
    font-size: 18px;
    font-style: italic;
    font-family: serif;
    background-color: white;
    border-radius: 30px;
    width: fit-content;
    margin: 24px auto 0;
    padding: 4px 12px;  

}

.Allergener {
        color: rgb(207, 207, 207);
        font-style: italic;
        font-weight: 700;
}

h4.Allergener {
    color: rgb(207, 207, 207);
    font-style: italic;
    text-align: center;
    font-weight: 700;
    text-decoration: underline;
}

.meny {
    display: grid;
    grid-template-columns: repeat(auto-fit, min(100%, 350px));
    gap: 40px;
    justify-content: center;
    max-width: 1130px;
    margin: 0 auto;
    background-color: #ff96ce;
    border-radius: 30px;
    padding: 30px;

}

.meny > h2 {
    grid-column: 1/-1;
    text-align: center;
    text-decoration: underline;
}

.form {
    max-width: 500px;
    margin: 30px auto;
    text-align: center;
    padding: 30px;
    border: 5px dotted #ff0088;
    background-color: #ff82b6;
    border-radius: 15px;
    box-sizing: border-box;
}

.form input[type="radio"] + label {
    font-weight: 400;
}

.form label {
    font-weight: 700;
}

#knapp:hover {
    background-color: #91004d;
    cursor:pointer;
}

#knapp {
    background-color: rgb(255, 245, 252);
    font-weight: 500;
    font-family: 'Fredoka';
    font-size: 18px;
    text-decoration: underline;

    display: flex;
    align-items: center;
    gap: 8px;
    margin: 0 auto;
    }

.map-scroll {
    max-width: 900px;
    height: 350px;
    margin: 0 auto;
    overflow: scroll;
}

#map {
    position: relative;
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg") no-repeat;
    cursor: crosshair;
}

.map-marker {
    position: absolute;
}

#headerLeverans {
    text-align: center;
}

</style>