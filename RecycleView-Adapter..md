MyAdapter

    public class MyAdapter extends RecyclerView.Adapter<MyHolder> {
    
    @NonNull
    @Override
    public MyHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        return new MyHolder(LayoutInflater.from(parent.getContext()).inflate(R.layout.cell_my_layout, parent, false));
    }
    
    
    @Override
    public void onBindViewHolder(@NonNull MyHolder holder, int position) {
        
    }
    
    @Override
    public int getItemCount() {
        return 0;
    }
    
   
    }

MyHolder

    class MyHolder extends RecyclerView.ViewHolder {
    public MyHolder(View itemView) {
        super(itemView);
    }
    }