Array type are checked again at runtime , but collection type checks happen in compile time .
public void animal(Animal[] animal){

}
this method accept Dog[] , Cat[] , Animal[]
but 
public void animal(ArrayList<Animal> animal){


}
this method don't accept ArrayList<Dog>
only allow ArrayList<Animal>


solution :
there is a way to create a method that can accept any subtype of Animal abstract class.


public void takeAnimal(ArrayList<? extends Animal> animals){

for(Animal animal : animals){
a.eat();
}
}

when we use wildCard in our declaration that means compiler won't let us allow to add anything to list.
When compiler see the wildcard declaration than compiler will Stop to add anything 
we can invoke any method .
we can do things with the list but can't use put or add



Alternative syntax for doing the samething 
public <T extends Animal> void takeThing(ArrayList<T> list){

}

this is more useful when we do have two same parameter
public <T extends Animal> void takeThing(ArrayList<T> list,ArrayList<T> list2){

}



