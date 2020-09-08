# Welcome to the color_flipper wiki!

### First steps to Javascript Learn by Doing Series!


> Main points: 
* `textContent`, `Math.floor`, `Math.random`, `.length`, 
* `document.body.style.backgroundColor`, `document.getElementById`, `document.querySelector`

````const colors = ["red", "green", "blue", "white", "black", "orange", "yellow", ;```
```const btn = document.getElementById("btn");```
```const color = document.querySelector(".color");```

```btn.addEventListener("click", function () {```
  ```const randomNumber = getRandomNumber();```
  ```// console.log(randomNumber);```

  ```document.body.style.backgroundColor = colors[randomNumber];```
  ```color.textContent = colors[randomNumber];```
```});```

```function getRandomNumber() {```
  ```return Math.floor(Math.random() * colors.length);```
```}````