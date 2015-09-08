Edm stands for Entity Data Model. This is the class that is responsible to hold all the information about the classes that will be persisted. It holds their data types like Integer, Double, String (VarChar), etc. The BASE.data.DataContext depends on a service and the service depends on an Edm. The DataContext actually retrieves the Edm from the service provided through the constructor. 

Here is how you'll use the Edm.

<pre>
BASE.require([
    "BASE.data.Edm"
], function(){

    var Edm = BASE.data.Edm;

    var Person = function(){
        this.id = null;
        this.firstName = null;
        this.lastName = null;
        this.dateOfBirth = null;
        this.hrAccount = null;
        this.addresses = [];
        this.permissions = [];
    };

    var HrAccount = function(){
        this.id = null;
        this.accountId = null;
        this.person = null;
        this.personId = null;
    };
    
    var Address = function(){
        this.id = null;
        this.street = null;
        this.city = null;
        this.state = null;
        this.zip = null;
        this.country = null;
        this.person = null;
        this.personId = null;
    };
   
    var Permission = function(){
        this.id = null;
        this.name = null;
        this.people = [];
    };  

    // Mapping class
    var PersonToPermission = function(){
        this.personId = null;
        this.permissionId = null;
    };

    var edm = new Edm();
    
    // Note that I didn't mention the complex properties like hrAccount etc. 
    // Complex properties are expressed in the relationships.
    edm.addModel({
        type: Person,
        collectionName: "people",
        properties: {
            id: {
                type: Integer,
                primaryKey: true,
                autoIncrement: true
            },
            firstName: {
                type: String
            },
            lastName: {
                type: String
            },
            dateOfBirth: {
                type: Date
            }
        }
    });

    edm.addModel({
        type: HrAccount,
        collectionName: "hrAccounts",
        properties: {
            id: {
                type: Integer,
                primaryKey: true,
                autoIncrement: true
            },
            accountId: {
                type: Integer
            },
            personId: {
                type: Integer
            }
        }
    });

    edm.addModel({
        type: Address,
        collectionName: "addresses",
        properties: {
            id: {
                type: Integer,
                primaryKey: true,
                autoIncrement: true
            },
            street: {
                type: String
            },
            city: {
                type: String
            },
            state: {
                type: String
            },
            zip: {
                type: String
            },
            country: {
                type: String
            },
            personId: {
                type: Integer
            }
        }
    });

    edm.addModel({
        type: Permission,
        collectionName: "permissions",
        properties: {
            id: {
                type: Integer,
                primaryKey: true,
                autoIncrement: true
            },
            name: {
                type: String
            }
        }
    });

    edm.addModel({
        type: PersonToPermission,
        collectionName: "personToPermissions",
        properties: {
            personId: {
                type: Integer
            },
            permissionId: {
                type: Integer
            }
        }
    });

    
    // Now add the relationships.
    edm.addOneToOne({
        type: Person,
        hasKey: "id",
        hasOne: "hrAccount",
        ofType: HrAccount,
        withKey: "id",
        withForeignKey: "personId",
        withOne: "person"
    });

    edm.addOneToMany({
        type: Person,
        hasKey: "id",
        hasMany: "addresses",
        ofType: Address,
        withKey: "id",
        withForeignKey: "personId",
        withOne: "person"
    });

    edm.addManyToMany({
        type: Person,
        hasKey: "id",
        hasForeignKey: "permissionId",
        hasMany: "permissions",
        ofType: Permission,
        withKey: "id",
        withForeignKey: "personId",
        withMany: "people",
        usingMappingType: PersonToPermission
    });

});


</pre>