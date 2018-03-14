
import UIKit

// data pass from FirstClass to SecondClass

       protocol FirstViewConDelegate {
    
    func firstViewDataPass(data: String)
    
    }

     class FirstViewController: UIViewController {
   
    var delegate: FirstViewConDelegate?
    
    override func viewDidLoad() {
        super.viewDidLoad()
       
        self.view.backgroundColor = .lightGray
        
        let firstVC = FirstViewController()
        let secondVC = SecondViewController()
        
        firstVC.delegate = secondVC
        firstVC.delegate?.firstViewDataPass(data: "ios developer")
        
    }

}

     class SecondViewController: UIViewController, FirstViewConDelegate {
    
    func firstViewDataPass(data: String) {
        
        print("===== \(data)")
    }
    
 
    override func viewDidLoad() {
        super.viewDidLoad()
       
        self.view.backgroundColor = .gray
    }
    
}


