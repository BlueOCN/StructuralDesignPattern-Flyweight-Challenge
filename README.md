## Structural Design Patterns: Flyweight

---

# Challenge
Now let's take a look at my solution to the exercise. As usual, yours might look a bit different than mine, and that's totally fine. So I've created a class called Animal Factory. This has a HashMap called Animals. Then there's a method called getAnimal. This checks, if the type of animal is already in the HashMap, and if it is, then it returns it. If it's not, then it creates a new one, adds it to the HashMap, and then returns that animal. 

Finally, in the Population Simulator class, I have a new field called Animal Factory, and inside there create Random Animal method. I'm setting the animal variable to animalFactory.getAnimal and passing in the random integer. So now if I run the app again, I can see in the console outputs that it's creating Lions and Tigers and they're showing different locations. But the object reference is the same for each Lion and each Tiger. So if for example, all the Lions end in 4ae and the Tigers end in 73c. So this is how I refactored the app to use the flyweight pattern, to save memory.

# Solution

PopulationSimulator is the client and entry point that requests Animal instances from AnimalFactory to create many logical animals without instantiating new objects each time. Animal is the Flyweight interface defining operations to read the shared identity and accept extrinsic location data. Lion and Tiger are Concrete Flyweights implementing Animal; they encapsulate intrinsic, shareable data (the animal type/model) while exposing setLocation/getLocation so the simulator supplies transient, extrinsic state at use time.

![UML Diagram](src/main/resources/StructuralDesignPattern-Flyweight-Challenge.svg)

AnimalFactory is the Flyweight Factory that holds a HashMap keyed by type and returns cached Animal instances, creating and storing a new Concrete Flyweight only when missing. This composition separates intrinsic from extrinsic state, centralizes instance management, and guarantees reuse. The architecture reduces memory footprint by limiting actual objects to one per species, improves scalability for large simulated populations, simplifies lifecycle and caching logic, and makes behavior easier to test by isolating shared state in flyweights and context in the simulator.