
        self.window = UIWindow(frame: UIScreen.main.bounds)
        let nav1 = UINavigationController()
        let mainStoryboard: UIStoryboard = UIStoryboard(name: "Main", bundle: nil)

        let first = mainStoryboard.instantiateViewController(withIdentifier: "HomeViewController") as! HomeViewController
        nav1.viewControllers = [first]
       // nav1.setNavigationBarHidden(true, animated: true)
       // nav1.title = "Home"
      first.tabBarItem.image = UIImage(named: "home")
        first.tabBarItem.title = "Home"

        let nav2 = UINavigationController()
        let second = mainStoryboard.instantiateViewController(withIdentifier: "HeadLineViewController") as! HeadLineViewController
        nav2.viewControllers = [second]
        //nav2.setNavigationBarHidden(true, animated: true)
       // nav2.title = "Headline"
        second.tabBarItem.image = UIImage(named: "home")
        second.tabBarItem.title = "Headline"
        

        let nav3 = UINavigationController()
        let third = mainStoryboard.instantiateViewController(withIdentifier: "HomeViewController") as! HomeViewController
        nav3.viewControllers = [third]
       // nav3.setNavigationBarHidden(true, animated: true)
       // nav3.title = "Video"
        third.tabBarItem.image = UIImage(named: "home")
        third.tabBarItem.title = "Video"



        let tabController = UITabBarController()
        tabController.viewControllers = [nav1,nav2,nav3]
        tabController.selectedIndex = 0


        self.window!.rootViewController = tabController
        self.window?.makeKeyAndVisible()
        
   