We’ll start of with the basic concept of starting an activity from a current activity.
<br>We use `Intent` to achieve this. As the name suggests Intents are intentions to perform something.</br>
<br>We can start adding data into the `Intent object`, we use the method defined in the Intent class `putExtra()` to store certain data as a key value pair or Bundle data object.</br>
<br>These key-value pairs are known as `Extras` in the sense we are talking about `Intents`.</br>

```java
      //creating and initializing an Intent object
      Intent i = new Intent(TopicsActivity.this, AnswersActivity.class);

      //attach the key value pair using putExtra to this intent
      Topic item = new Topic();
      i.putExtra("TOPIC", item);

      //starting the activity
      startActivity(i);
```

### Retrieving data from intent
We can also pass Java class objects through bundles, maybe an `ArrayList`, `HashMap`, or any type of object, we can `serialize` in one end get it at the other end.
<br>To put an object to a bundle, we use `putSerializabel("KEY", OBJECT)`</br>
```java
      //get the current intent
      Intent intent = getIntent();

      //if you have used any other type of data, you should use the 
      //particular getExtra method to extract the data from Intent
      Topic topic = (Topic) intent.getSerializableExtra("TOPIC");
```