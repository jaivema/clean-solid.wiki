```javascript
//06-classes-a
//
type Gender = 'M' | 'F';

// por defecto , si no se declara la propiedad de acceso, se accede directamente a ellos y es de carácter public

class Person1 {
    //     <atributos> - <tipos o tipados>
    private name: string;
    public gender: Gender;
    public birthdate: Date;

    // El constructor es un método especial que se ejecuta cuando se crea una instancia de la clase. Su función es asignar los valores de los parámetros a las atributos de la clase.
                //<-----------------parámetros--------------->
    constructor(name: string, gender: Gender, birthdate: Date){
        this.name = name;
        this.gender = gender;
        this.birthdate = birthdate;
    }

    // Una propiedad es una forma controlada de acceder a los atributos de una clase, generalmente utilizando métodos get y set ('getName' y 'setName').
    // Propiedad 'getName' para el atributo 'name'.
    get getName(): string {
        return this.name;
    }
    set setName(value: string) {
        if (value.length > 0) {
            this.name = value;
        } else {
            throw new Error("El nombre no puede estar vacío.");
        }
    }
}


class Person2 {
    constructor(
        public name: string, 
        public gender: Gender, 
        public birthdate: Date
    ){}
}

const newPerson1 = new Person1('Jaime', 'M', new Date('1979-02-09'));
const newPerson2 = new Person2('Jaime V.', 'M', new Date('1979-02-09'));
console.log({ newPerson1 });
console.log({ newPerson2 });

```