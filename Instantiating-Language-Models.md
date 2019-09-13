After the MAL specification is created for the domain under study, it is time to create models and run simulations on them. A model is practically an instantiation of some assets and the connections between them. Each model created is considered one test case. In the case of MAL, a model is created using Java code which is constituted of four main parts: i) the instantiation of the assets and the specification of their defenses, ii) the creation of connections between those assets, iii) specification of the attacker's entry/starting point, and finally iv) the realization of some assessments, called assertions, over attack steps that will produce output regarding the successful or unsuccessful compromise of those attack steps.

The first step, the instantiation of the assets is done by created new instances of the Java classes corresponding to the assets and specifying boolean values for their defenses, if any. Second, the establishment of the connections between those assets is done by using the corresponding "add" function, which is provided by the compiler, to add a connection between two instances. The alias of the corresponding endpoint for each association, as specified on the MAL specification, is used as the name of the add function that must be used for the corresponding asset. Finally, the assertions are performed, again by using the compiler provided assert methods, on the attack steps of the assets instances and could be one among the ones found on Table \ref{table:assertions}.

Below is an example of a simple test case in which the three different sections described above are shown:
```Section 1: Asset instantiation
Teacher teach = new Teacher("Teach");
Computer teachComp = new Computer("TeacherComputer", true);
Firewall firewall = new Firewall("Firewall");

Section 2: Asset connections and attacker creation
teach.addTeacherComputer(teachComp);
teachComp.addFirewall(firewall);

Attacker attacker = new Attacker();
attacker.addAttackPoint(teachComp.malwareInfection);
attacker.attack(); // Start simulation 

Section 3: Assertions
teachComp.interceptTraffic.assertCompromisedInstantaneously();
teachComp.retrievePassword.assertUncompromised();
```

It must be noted that a DSL project in MAL is in fact a Java Maven project. The test case .java files should be placed under the src/test/java directory and have the word "Test" in their filenames.

For the test case(s) to be run and the simulations results to be produced it is needed to compile and run the DSL's Maven project of the language using the following command in the terminal:

`mvn clean install`