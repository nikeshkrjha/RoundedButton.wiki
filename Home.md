Welcome to the RoundedButton wiki!
## Customization of the button
If you don't need the **toggle** behavior you can make the following changes in the _RoundedRectButton.swift_ file:

        override func layoutSubviews(){
        super.layoutSubviews()
        layer.cornerRadius = frame.height / 2
        backgroundColor = UIColor.green //selectedState ? UIColor.white : UIColor.clear
        self.titleLabel?.textColor = selectedState ? UIColor.green : UIColor.white
        }
    
        override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        //self.selectedState = !self.selectedState
        //self.layoutSubviews()
        }
