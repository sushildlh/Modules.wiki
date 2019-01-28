Date picker with full validation about the text......  

      private void datePicker() {
        
        Calendar calendar = Calendar.getInstance();
        final SimpleDateFormat dateFormatter = new SimpleDateFormat("dd-MMM-yyyy", Locale.US);
        final SimpleDateFormat sendDate = new SimpleDateFormat("yyyy-MM-dd", Locale.US);
        
        DatePickerDialog datePickerDialog = new DatePickerDialog(getActivity(), new DatePickerDialog
                .OnDateSetListener() {
            public void onDateSet(DatePicker view, int year, int monthOfYear, int dayOfMonth) {
                Calendar selectedDate = Calendar.getInstance();
                selectedDate.set(year, monthOfYear, dayOfMonth);
                
                editText.setText(dateFormatter.format(selectedDate.getTime()).toString());
                editText.setTag(sendDate.format(selectedDate.getTime()).toString());
                editText.setError(null);
                editText.setCompoundDrawables(null, null, activity.getResources().getDrawable(android.R.drawable.ic_menu_my_calendar), null);
                
                
            }
            
        }, calendar.get(Calendar.YEAR), calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH));
        datePickerDialog.getDatePicker().setMaxDate(Calendar.getInstance().getTimeInMillis());
        
        if (!editText.getTag().toString().isEmpty()) {
            String[] values = editText.getTag().toString().split("-");
            datePickerDialog.getDatePicker().updateDate(Integer.parseInt(values[0]), Integer.parseInt(values[1]) - 1, Integer.parseInt(values[2]));
        }
        datePickerDialog.show();
        }

Set your string to you editText.

                String string = "11-10-2011";
                editText.setTag(petInfoData.getDob());
                DateFormat formatter = new SimpleDateFormat("yyyy-MM-dd");
                try {
                    Date date = (Date) formatter.parse(string);
                    editText.setText(new SimpleDateFormat("dd-MMM-yyyy", Locale.US).format(date.getTime()));
                } catch (Exception e) {
                    editText.setText("");
                }

Validation for editText
        
        public boolean isCheck() {
        Animation shake = AnimationUtils.loadAnimation(getActivity(), R.anim.shake);
        boolean flag = true;
        if (editText.getText().toString().isEmpty()) {
            editText.startAnimation(shake);
            flag = false;
            editText.setError("Please Select Record Date.");
        }
        return flag;
        }

Output 
Date Picker   
![](https://i.stack.imgur.com/oTBdq.png)

EditText   
![](https://i.stack.imgur.com/CZDbt.png)