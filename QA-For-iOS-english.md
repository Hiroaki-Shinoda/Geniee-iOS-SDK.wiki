## Frequently Asked Questions (Q&A)

Q: Is there a type of SDK that does not use "ARC".

A: By enabling the ARC to a non-ARC project, you can correctly link SDK of the ARC.  
     [ARC Enable configuration steps](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)  
     In addition, ARC enabled setting will never be short of an impact on the library of other non-ARC.

---

Q: APP_ID to be set in the SDK What kind of ID do.

A: It is management for the ID issued by AdsDeliveryZone from Geniee.

---

Q: Can you tell us the meaning of the type of set to SDK `adSizeType` argument?

A: If you want to know about kind of argument, please see the document [setting of ad size type].

---

Q: AdsZone of 320x100 size has been displayed shifted to upper position on Screen.  
   What do I need to do?

A: It is necessary to set `GNAdSizeTypeW320H100` to `adSizeType` parameters that are in SDK implementation source.

---

Q: There is a `Undefined _OBJC_CLASS _ $ _ ASIdentifierManager` build errors.  
   What I do ?

A: Please add `AdSupport.framework` framework to Xcode project.

---

Q: Does SDK supports the 64 bit?

A: Yes, SDK support both 32 bit / 64 bit.

---

Q: Does SDK support Swift language?

A: Yes, by using the Objective-C bridging header, SDK can support Swift language.

---

Q: I have a trouble, ads does not display on Screen.

A: I ask you to confirm under following.  

- Do you confirm setting `APP_ID` for ads delivery to SDK?  
- Is it registered AdSource to `APP_ID` zone?  
- Is Delivery status of AdSource registered "Delivery Now"?  
- You saw debug log outputted, and then do you check error in output logs? 

  If you can not resolve even it on confirmation of the above, please contact our media sales representative.   (media@geniee.co.jp)