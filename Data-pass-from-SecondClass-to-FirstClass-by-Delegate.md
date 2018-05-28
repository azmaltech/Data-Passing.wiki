
    import UIKit

    // note: data will be pass after user reaching SecondClass

    // data pass from SecondClass to FirstClass by Delegate



           class FirstViewController: UIViewController, SecondViewConDelegate {
    
           func secondViewConData(data: String) {
        
        print("Dubarta  \(data) ")
       }
   
  
    override func viewDidLoad() {
        super.viewDidLoad()
       
        self.view.backgroundColor = .lightGray
        
        }

     }

        protocol SecondViewConDelegate {
    func secondViewConData(data: String)
         }

          class SecondViewController: UIViewController {
    
    var delegate: SecondViewConDelegate?
 
    override func viewDidLoad() {

        super.viewDidLoad()
       
        self.view.backgroundColor = .gray
        
        let secondViewCon = SecondViewController()
        let firstViewCon = FirstViewController()
        secondViewCon.delegate = firstViewCon
        secondViewCon.delegate?.secondViewConData(data: "friend list test")
        }
    
       }



