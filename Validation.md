Cleandroid provides a powerful validation component that you can use to validate views or POJOs. The validation constraints are defined by the org.cleandroid.validation.annotation package's annotations, you can validate a credit card number, an email address, a website URL, and more!

###Views validation
to validate an android view, such as an EditText, you should declare it as a field in your activity and annotate it with one or more constraint annotation, take a look at the following example:

    public class MyActivity extends Activity{
        
        @NotBank
        @CreditCard
        @View(R.id.ccNumber)
        EditText creditCardNumber;

        @OnClick(R.id.payBtn)
        public void pay(){
             Validator validator = new Validator(this);
             ConstraintSet ccConstraints = validator.validateView(creditCardNumber);
             if(ccConstraints.isValid()){
                 //... do something
             }
             else {
                List<String> errorMessages = ccConstraints.getAllMessages();
                // show alerts...
             }
        }

    }


  