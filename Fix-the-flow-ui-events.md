# Javascript
Ik heb bij elk van de interacties de javascript opgebouwd op deze manier:

```javascript
let interaction2 = document.querySelector('a:nth-of-type(1)')
interaction2.addEventListener('click', jumpHandler2)

function jumpHandler2() {
  interaction2.classList.toggle('move')
}

```


# Css
Ik heb voor elke animatie keyframes gebruikt op deze manier.

```css
.grow {
  animation: grow1 1s 1;
}

@keyframes grow1 {
  0% {
    scale: 1;
  }
  80% {
    scale: 40;
  }
  100% {
    scale: 1;
  }
}

```


