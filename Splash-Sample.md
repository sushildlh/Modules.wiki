        
            new Handler().postDelayed(new Runnable() {
                        @Override
                        public void run() {                       
                                startActivity(new Intent(activity, MainActivity.class).setFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK));
                          
                        }
                    }, 2000);