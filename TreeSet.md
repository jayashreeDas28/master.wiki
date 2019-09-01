TreeSet elements must be comparable 

TreeSet can't guess what developer thinking to sort means which field should be used for sorting purpose 
so it's required to pass comparable object .


so we can use implements java.lang.Comparable 
or java.util.Comparator 


Example 👍 
suppose we want to use an element named Book than there is two way we can describe 


Class Book implements comparable<Book> {
   String title ;
   public Book(String title){
   this.title = title ;
   }
   public String getTile(){
    return title ;
  }
   public int compareTo(Book b){
   return title.compareTo(b.getTitle());
  }

}




2nd way 👍 
public class BookCompare implements Comparator<Book>{

public int compare(Book one , Book two){
return one.getTitle().compareTo(two.getTitle());
}

}

