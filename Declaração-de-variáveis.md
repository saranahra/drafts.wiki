# Declarando variáveis:
var x = 1;
let y = 1;

# Declaração de constante (valor imutável):
const z = 1;

Diferença entre eles:
x = 2;
console.log (x);
//retorna 2

y = 2;
console.log (y);
//retorna 2

# Declaração de função (escopo):

class Ponto {
  x: number
  constructor (x: number)
{
   this.x = x
}
}
var x = new Ponto (10)
console.log (x)

function Multiplicar (x: number, y: number=2){
  let z: number
  z = x*y
  return z
}
console.log (Multiplicar (3, 4))

let f = (x: number, y:number) :number => x*y
let g = (x: number, y: number) :number => (return x*y)

console.log(f(3, 4))
console.log(g(3, 4))

