

    import UIKit

    protocol FirstVCDelegate{
    
        func passData(data: String)
    }

    class FirstVC{
        var delegate: FirstVCDelegate?
    }

    class SecondVC: FirstVCDelegate{
    
        func passData(data: String) {
        
       print("he said - \(data)")
    }
 
    }


    let firstVC = FirstVC()
    let secondVC = SecondVC()

    firstVC.delegate = secondVC
    firstVC.delegate?.passData(data: "ios developer")
