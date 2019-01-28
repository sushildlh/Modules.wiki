Get the date and time of mobile files

        Uri uri =  intent.getData;
        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");
        Cursor cursor = activity.getContentResolver().query(uri, null, null,
                null, null);
        cursor.moveToFirst();
        int column_index_date_taken = cursor
                .getColumnIndexOrThrow(MediaStore.Images.Media.DATE_TAKEN);
        int column_index_date_added = cursor
                .getColumnIndexOrThrow(MediaStore.Images.Media.DATE_ADDED);
        
        String dateTaken = cursor.getString(column_index_date_taken);
        String dateAdded = cursor.getString(column_index_date_added);

        if (dateTaken != null)
            Log.e("sam", sdf.format(Long.parseLong(dateTaken))+" "+sdf.format(Long.parseLong(dateTaken)));