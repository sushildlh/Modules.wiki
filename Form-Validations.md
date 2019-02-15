        private boolean checkAllFields() {
        boolean flag = true;
        Animation shake = AnimationUtils.loadAnimation(context, R.anim.shake);
        if (mName.getText().toString().isEmpty()) {
            mName.setError("Full Name Cannot be empty.");
            mName.startAnimation(shake);
            flag = false;
        }
        
        String email = mEmail.getText().toString();
        if (email.isEmpty()) {
            mEmail.setError("Email Cannot be empty.");
            mEmail.startAnimation(shake);
            flag = false;
        } else if (!Patterns.EMAIL_ADDRESS.matcher(email).matches()) {
            mEmail.setError("Enter Valid Email Address.");
            mEmail.startAnimation(shake);
            flag = false;
        }
        
        if (mNumber.getText().toString().isEmpty()) {
            mNumber.setError("Phone Cannot be empty.");
            mNumber.startAnimation(shake);
            flag = false;
        }
        
        if (mPassword.getText().toString().length() < 6 && !this.flag) {
            mPassword.setError("Password must be 6 or more words.");
            mPassword.startAnimation(shake);
            flag = false;
        }
        
        if (!mConfirm.getText().toString().equals(mPassword.getText().toString()) && !this.flag) {
            mConfirm.setError("Both passwords don't match.");
            mConfirm.startAnimation(shake);
            flag = false;
        }
        
        return flag;
        }

shake.xml

    <?xml version="1.0" encoding="utf-8"?>
    <translate xmlns:android="http://schemas.android.com/apk/res/android"
    android:duration="500"
    android:fromXDelta="0"
    android:interpolator="@anim/cycle"
    android:toXDelta="10" />

cycle.xml

    <?xml version="1.0" encoding="utf-8"?>
    <cycleInterpolator xmlns:android="http://schemas.android.com/apk/res/android"
    android:cycles="6" />