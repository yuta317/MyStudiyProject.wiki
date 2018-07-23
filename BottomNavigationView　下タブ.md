BottomNavigationViewにリスナーをセットする

````        
BottomNavigationView.setOnNavigationItemSelectedListener(mOnNavigationItemSelectedListener);
````

mOnNavigationItemSelectedListenerを作成する
どのタブを選択したのかここで分岐する
``````
    private val mOnNavigationItemSelectedListener = BottomNavigationView.OnNavigationItemSelectedListener { item ->
        when (item.itemId) {
            R.id.navigation_home -> {
                Toast.makeText(applicationContext, "home", Toast.LENGTH_SHORT).show()
                return@OnNavigationItemSelectedListener true
            }
            R.id.navigation_dashboard -> {
                Toast.makeText(applicationContext, "dashboard", Toast.LENGTH_SHORT).show()
                return@OnNavigationItemSelectedListener true
            }
            R.id.navigation_notifications -> {
                Toast.makeText(applicationContext, "notifications", Toast.LENGTH_SHORT).show()
                return@OnNavigationItemSelectedListener true
            }
        }
        false
    }

``````