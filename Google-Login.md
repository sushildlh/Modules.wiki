
Initialization of GoogleSignInOptions, GoogleSignInClient And Button.

        findViewById(R.id.gmail).setOnClickListener(this);
        GoogleSignInOptions gso = new GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
                .requestEmail()
                .build();
    
        GoogleSignInClient mGoogleSignInClient = GoogleSignIn.getClient(activity, gso);

use this on Button Click 

         Intent signInIntent = mGoogleSignInClient.getSignInIntent();
         startActivityForResult(signInIntent, 101);

You will get your result `onActivityResult` method 

    @Override
       public void onActivityResult(int requestCode, int resultCode, Intent data) {
        
        if (requestCode == 101) {
            // The Task returned from this call is always completed, no need to attach
            // a listener.
            Task<GoogleSignInAccount> task = GoogleSignIn.getSignedInAccountFromIntent(data);
            handleSignInResult(task);
        } 
        super.onActivityResult(requestCode, resultCode, data);
      }

All process of getting user Data.

    private void handleSignInResult(Task<GoogleSignInAccount> completedTask) {
        try {
            GoogleSignInAccount account = completedTask.getResult(ApiException.class);
            Log.d("sam",account.getDisplayName()+" "+account.getEmail()+" "+account.getId());
            // Signed in successfully, show authenticated UI.
            // ..updateUI(account);
        } catch (ApiException e) {
            // The ApiException status code indicates the detailed failure reason.
            // Please refer to the GoogleSignInStatusCodes class reference for more information.
            Log.d("sam", "signInResult:failed code=" + e.getStatusCode());
        }
       }

Sign Out from App call these method

    private void signOut() {
    mGoogleSignInClient.signOut()
            .addOnCompleteListener(this, new OnCompleteListener<Void>() {
                @Override
                public void onComplete(@NonNull Task<Void> task) {
                    // ...
                }
            });
     }

Google Developer [Link](https://developers.google.com/identity/sign-in/android/v1/start-integrating)

### Note: Please Config your manifest and gradle before using this code.