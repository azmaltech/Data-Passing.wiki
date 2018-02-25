

import UIKit


    class ReceivingVC: UIViewController, DataSentDelegate {
    
    @IBOutlet weak var receivingLabel: UILabel!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
    }
    
    func userDidEnterData(data: String) {
        receivingLabel.text = data
    }
    
    //// connect delegate by segue
    //    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
    //        if segue.identifier == "showSendingVC" {
    //            let sendingVC: SendingVC = segue.destination as! SendingVC
    //            sendingVC.delegate = self
    //        }
    //    }
    
    @IBAction func nextPageView(_ sender: Any) {
        
        if let sendViewCon = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: "SendingVC") as? SendingVC {
            
            sendViewCon.delegate = self
            self.navigationController?.present(sendViewCon, animated: true, completion: nil)
        }
    }
}


     protocol DataSentDelegate {

    func userDidEnterData(data: String)
}


      class SendingVC: UIViewController {
    
    @IBOutlet weak var dataEntryTextField: UITextField!
    
    var delegate: DataSentDelegate? = nil
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
    }
    
    @IBAction func sendBtnWasPressed(_ sender: AnyObject) {
        
        print("send btn click 1")
        
        
        if delegate != nil {
            print("send btn click 2")
            
            if dataEntryTextField.text != nil {
                
                print("send btn click 3")
                let data = dataEntryTextField.text
                delegate?.userDidEnterData(data: data!)
                dismiss(animated: true, completion: nil)
            }
        }
        
    }
    
}
