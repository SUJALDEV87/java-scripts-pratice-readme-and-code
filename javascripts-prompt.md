

```javascript

        let a = prompt("ENTER YOUR NAME :");
        let b = parseFloat(prompt("ENTER YOUR SALARY"))

        let c = parseFloat(prompt("ENTER YOUR HFF"))
        let d = parseFloat(prompt("ENTER YOUR PFF"))
        let data = (b + c) - d;

        document.body.innerHTML = "<br> name: " + a;
        document.body.innerHTML += "<br> salary: " + b;
        document.body.innerHTML += "<br> HFF: " + c;
        document.body.innerHTML += " <br>PFF: " + d;
        document.body.innerHTML += " <br><b>your data: " + data + "</b>";


```