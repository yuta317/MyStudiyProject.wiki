BottomNavigationViewにリスナーをセットする

````        
BottomNavigationView.setOnNavigationItemSelectedListener(mOnNavigationItemSelectedListener);
````

mOnNavigationItemSelectedListenerを作成する
どのタブを選択したのかここで分岐する
``````
 private BottomNavigationView.OnNavigationItemSelectedListener mOnNavigationItemSelectedListener
            = new BottomNavigationView.OnNavigationItemSelectedListener() {

        @Override
        public boolean onNavigationItemSelected(@NonNull MenuItem item) {
            switch (item.getItemId()) {
                case R.id.navigation_home:
                    Toast.makeText(getApplicationContext(), "home", Toast.LENGTH_SHORT).show();
                    return true;
                case R.id.navigation_dashboard:
                    Toast.makeText(getApplicationContext(), "dashboard", Toast.LENGTH_SHORT).show();
                    return true;
                case R.id.navigation_notifications:
                    Toast.makeText(getApplicationContext(), "notifications", Toast.LENGTH_SHORT).show();
                    return true;
            }
            return false;
        }
    };

``````