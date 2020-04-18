### 1. Create item layout `item.xml` for RecyclerView.
**Note:** for CardView in `gradle` need add dependency `implementation 'androidx.cardview:cardview:1.0.0'`.
```xml
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/cv_topic"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_centerHorizontal="true"
    android:layout_margin="20dp"
    app:cardBackgroundColor="#EBF6FF" >

    <TextView
        android:id="@+id/text_view_topic"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="10dp"
        android:text=""
        android:focusable="true"
        android:clickable="true" />

</androidx.cardview.widget.CardView>
```

### 2. In Activity layout 'activity_questions.xml' add RecyclerView.
**Note:** for RecyclerView in `gradle` need add dependency implementation `'androidx.recyclerview:recyclerview:1.1.0'`.
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".QuestionsActivity">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rv_topics"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### 3. Create RecyclerView Adapter.
RecyclerView adapter populates data in the item layout views from the given list of items.
<br>**Note:** if you need set a click listener to a RecyclerView read [here.](https://github.com/MargaritaOstrovskaia/Android---DMVMotorcycleTest/wiki/Set-a-click-listener-to-a-RecyclerView)</br>
```java
public class RVTopicsAdapter extends RecyclerView.Adapter<RVTopicsAdapter.TopicViewHolder> {
    private final ArrayList<Topic> topics;

    RVTopicsAdapter(ArrayList<Topic> topics) {
        this.topics = topics;
    }

    @Override
    public void onAttachedToRecyclerView(@NonNull RecyclerView recyclerView) {
        super.onAttachedToRecyclerView(recyclerView);
    }

    @NonNull
    @Override
    public TopicViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.item_topic, parent, false);
        return new TopicViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull TopicViewHolder holder, final int position) {
        Topic item = topics.get(position);
        String text = String.format("%s (%d)", item.getTitle(), item.getCountOfQuestions());
        holde.tv.setText(text);
    }

    @Override
    public int getItemCount() {
        return topics.size();
    }

    static class TopicViewHolder extends RecyclerView.ViewHolder {
        CardView cv;
        TextView tv;

        TopicViewHolder(@NonNull View itemView) {
            super(itemView);
            cv = itemView.findViewById(R.id.cv_topic);
            tv = itemView.findViewById(R.id.text_view_topic);
        }
    }
}
```

### 4. Add RecyclerView initialization in Activity.
`RecyclerView` is configured in onCreate method of `QuestionsActivity` by setting adapter, layout manager.
```java
        RecyclerView rv_topics = findViewById(R.id.rv_topics);
        LinearLayoutManager llm = new LinearLayoutManager(this);
        rv_topics.setLayoutManager(llm);
        rv_topics.setAdapter(new RVTopicsAdapter(topics));
```