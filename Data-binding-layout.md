Data binding layout have three things.
 
**Model** 
**View**
**Presenter**
 
**Model**
Model is a class which is responsible for carrying data. Here it carry data and bind it to view.
View 
Views are the layout in which model class is bind. 
Presenter
Presenter are class which have all the action perform on UI. 
 
 
Model, View and Presenter  all are bind together, with the help of data binding. Let us see how its works.   
public class User {
    private String username;
    private String password;

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }
}
 
 
 
 
User is a model class which  is going to bind with View,which is hear a LinearLayout.  Here I am using three tags. 
 
layout
data
variable
 
 <?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
   <data>
       <variable name="user" type="databinding.rajendra.databindingexample.model.User"/>
   </data>
  
 
<LinearLayout
   xmlns:android="http://schemas.android.com/apk/res/android"
   xmlns:app="http://schemas.android.com/apk/res-auto"
   xmlns:tools="http://schemas.android.com/tools"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   app:layout_behavior="@string/appbar_scrolling_view_behavior"
   tools:context="databinding.rajendra.databindingexample.MainActivity"
   tools:showIn="@layout/activity_main">
 
   <TextView
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       android:text="@{user.username}"
       app:layout_constraintBottom_toBottomOf="parent"
       app:layout_constraintLeft_toLeftOf="parent"
       app:layout_constraintRight_toRightOf="parent"
       app:layout_constraintTop_toTopOf="parent"/>
   <TextView
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       android:text="@{user.password}"
       app:layout_constraintBottom_toBottomOf="parent"
       app:layout_constraintLeft_toLeftOf="parent"
       app:layout_constraintRight_toRightOf="parent"
       app:layout_constraintTop_toTopOf="parent"/>
 
</LinearLayout>
</layout>
 
 
 
<layout></layout> is a parent tag which start the data binding, then <data></data> it  bind the model class with layout, then <variable></variable> comes  it import the model class which is going to bind with view layout. 
 
Now let us discuss how model class variable is bind with view component like TextView.  
Let’s us see on the above example 
      android:text="@{user.password}"
Like this  user  password values is get connected with component textview. 
 
Now let’s us discuss how  to bind view with the particular activity.  
 
