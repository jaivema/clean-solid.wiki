```javascript

//06-classes-a
//
// PRINCIPIO DE RESPONSABILIDAD ÚNICA //////////////////////////////////////
// En herencia de clases es complicado de manejar

class Person {
    constructor(public name: string, public gender: Gender, public birthdate: Date){}
    
    toString(){
        return `${this.name}, ${this.gender}, ${this.birthdate}`;
    }
}

//en este punto, al extends, a User adquiere todas las propiedades de Person
class User extends Person {
    public lastAccess: Date;
    
    constructor(
        //características propias para User
        public email: string,
        public role: string,
        //características de Person. Es necesario inicializar las propiedades de Person - que es el padre Llamando al constructor
        name: string, 
        gender: Gender, 
        birthdate: Date,
    ) {
        //mando a llamadar al constructor del padre con super()
        super(name, gender, birthdate);
        this.lastAccess = new Date();
    }

    //método para comprobar las credenciales en User
    checkCredentials() {
        return true;
    }
    
}

//La herencias mediante 'extends' significa que debes cumplir todos los requisitos (atributos) que el constructor del padre necesite.
class UserSettings extends User {
    constructor(
        public workingDirectory: string,
        public lastFolderOpen: string,
        email: string,
        role: string,
        name: string, 
        gender: Gender, 
        birthdate: Date
    ){super(email, role, name, gender, birthdate)}
}

const userSettings = new UserSettings("home/jaime", "/home", "j@jv.com", "Admin", "Jaime", "M", new Date);
console.log({userSettings}); 

// El método checkCredentials se hereda de User y toString se heredan de Person.
console.log(userSettings.checkCredentials(), userSettings.toString());
```