     class CustomTabBarController: UITabBarController{
        override func viewDidLoad() {
        super.viewDidLoad()

        let controller = RegistrationViewController()
        controller.navigationItem.title = "Registration"
        let navigationController = UINavigationController(rootViewController: controller)

        navigationController.title = "Web2"
       navigationController.tabBarItem.image = UIImage(named: "letter")?.withRenderingMode(.alwaysOriginal)


        let greenController = GreenViewController()
        greenController.navigationItem.title = "Green"
        let greenNavigationController = UINavigationController(rootViewController: greenController)

        greenNavigationController.tabBarItem.title = "Green2"
        greenNavigationController.tabBarItem.image = UIImage(named: "letter")?.withRenderingMode(.alwaysOriginal)


        let darkgrayController = DarkGrayViewController()
        darkgrayController.navigationItem.title = "DarkGray"
        let darkgrayNavigationController = UINavigationController(rootViewController: darkgrayController)
        darkgrayNavigationController.tabBarItem.title = "DarkGray2"
        darkgrayNavigationController.tabBarItem.image = UIImage(named: "letter")?.withRenderingMode(.alwaysOriginal)


        viewControllers = [navigationController,greenNavigationController,darkgrayNavigationController]

        tabBar.isTranslucent = false

        let topBorder = CALayer()
        topBorder.frame = CGRect(x: 0,y: 0, width: 1000, height: 0.5)
        topBorder.backgroundColor = UIColor.gray.cgColor

        tabBar.layer.addSublayer(topBorder)
        tabBar.clipsToBounds = true
        //tabBar.barTintColor = .white
    }

}