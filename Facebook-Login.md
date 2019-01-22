        
Initialization of CallBackManager And Button.

        CallbackManager  callbackManager = CallbackManager.Factory.create();
        Button loginButton = (Button) view.findViewById(R.id.facebook);
        loginButton.setOnClickListener(this);

And use this facebookIntegration() method in your onClick method.

      private void facebookIntegration() {
        
        LoginManager.getInstance().logInWithReadPermissions(this, Arrays.asList("email"));
        //  LoginButton.setLoginBehavior(LoginBehavior.WEB_ONLY);
        LoginManager.getInstance().registerCallback(callbackManager,
                new FacebookCallback<LoginResult>() {
                    @Override
                    public void onSuccess(LoginResult loginResult) {
                        // App code
                        
                        Bundle facebookBundle = getFacebookData(loginResult.getAccessToken());
                        
                    }
                    
                    @Override
                    public void onCancel() {
                        //  Log.d("sam", "cancel");
                        // App code
                    }
                    
                    @Override
                    public void onError(FacebookException exception) {
                        // Log.d("sam", new Gson().toJson(exception));
                        // App code
                    }
                });
    }
    
    private Bundle getFacebookData(final AccessToken token) {
        final Bundle facebookBundle = new Bundle();
        facebookBundle.putString("fields", "id,name,email");
        
        GraphRequest request = GraphRequest.newMeRequest(token,
                new GraphRequest.GraphJSONObjectCallback() {
                    
                    @Override
                    public void onCompleted(JSONObject object, GraphResponse response) {
                        String name = "", email = "", id = "";
                        try {
                            name = object.getString("name");
                        } catch (JSONException e) {
                            name = "";
                            e.printStackTrace();
                            
                        }
                        
                        try {
                            email = object.getString("email");
                        } catch (JSONException e) {
                            email = "";
                            e.printStackTrace();
                            
                        }
                        
                        try {
                            id = object.getString("id");
                        } catch (JSONException e) {
                            id = "";
                            e.printStackTrace();
                            
                        }
                        
                        Log.d("sam", name + " " + email + " "+ id);
                        
                        Log.d("sam", "Object = " + object.toString());
                        
                    }
                });
        request.setParameters(facebookBundle);
        request.executeAsync();
        
        
        return facebookBundle;
     }

And use your callbackManager.onActivityResult() method of your activity or fragment onActivityResult method.

    @Override
       public void onActivityResult(int requestCode, int resultCode, Intent data) {
         callbackManager.onActivityResult(requestCode, resultCode, data);
         super.onActivityResult(requestCode, resultCode, data);
      }

### Note:  Please Config your manifest and gradle before using this code.