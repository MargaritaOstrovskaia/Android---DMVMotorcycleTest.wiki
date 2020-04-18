If you’ve used a `RecyclerView`, you may know that they don’t have a `setOnItemClickListener` as ListView had, so we have to create our own way to do it. 

This mechanism consists of passing the `listener` as a parameter to the constructor and then assign it when I bind the data to the view in `onBindViewHolder`.

You'll first need an interface that specifies listener’s behaviour.

In `RVTopicsAdapter` class create interface `OnItemClickListener` and change constructor:
```java
    public interface OnItemClickListener {
        void onItemClick(Topic item);
    }
    private final OnItemClickListener listener;
    private final ArrayList<Topic> topics;

    RVTopicsAdapter(ArrayList<Topic> topics, OnItemClickListener listener) {
        this.topics = topics;
        this.listener = listener;
    }
```

Next, I create `bind` method in `TopicViewHolder` class:
```java
    static class TopicViewHolder extends RecyclerView.ViewHolder {
        CardView cv;
        TextView tv;

        TopicViewHolder(@NonNull View itemView) {
            super(itemView);
            cv = itemView.findViewById(R.id.cv_topic);
            tv = itemView.findViewById(R.id.text_view_topic);
        }

        void bind(final Topic item, final OnItemClickListener listener) {
            String text = String.format("%s (%d)", item.getTitle(), item.getCountOfQuestions());
            tv.setText(text);
            tv.setOnClickListener(new View.OnClickListener() {
                @Override public void onClick(View v) {
                    listener.onItemClick(item);
                }
            });
        }
    }
```

And then call `bind` method in `onBindViewHolder`
```java
    @Override
    public void onBindViewHolder(@NonNull TopicViewHolder holder, final int position) {
        holder.bind(topics.get(position), listener);
    }
```

Now I need set listener in my `QuestionsActivity`:
```java
            RecyclerView rv_topics = findViewById(R.id.rv_topics);
            LinearLayoutManager llm = new LinearLayoutManager(this);
            rv_topics.setLayoutManager(llm);

            final RVTopicsAdapter adapter = new RVTopicsAdapter(topics, new RVTopicsAdapter.OnItemClickListener() {
                            @Override
                            public void onItemClick(Topic item) {
                                int a = 5;
                            }
                        });
            rv_topics.setAdapter(adapter);
```

Full Adapter file [here.](https://github.com/MargaritaOstrovskaia/Android---DMVMotorcycleTest/blob/master/DMVMotorcycleTest/app/src/main/java/com/ostrov/dmvmotorcycletest/RVTopicsAdapter.java)