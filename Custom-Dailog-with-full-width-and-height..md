Try to set Dailog with context. If you want to change style then directly use your style in `new Dialog(context, your_style_here);`

     Dialog dialog = new Dialog(context);
     dialog.setContentView(R.layout.your_layout_here);
     dialog.getWindow().setLayout(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT);
     dialog.show();

