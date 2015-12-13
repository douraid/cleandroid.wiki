Cleandroid provides a powerful validation component that you can use to validate views or POJOs. The validation constraints are defined by the org.cleandroid.validation.annotation package's annotations, you can validate a credit card number, an email address, a website URL, and more!

###Views validation
to validate an android view, such as an EditText, you should declare it as a field in your activity and annotate it with one or more constraint annotation, take a look at the following example:

    import org.cleandroid.validation.*;
    import org.cleandroid.validation.annotation.*;
    //....
    public class MyActivity extends Activity{
        
        @NotBank(message="Please type your name")
        @View(R.id.edName)
        private String name;

        @Range(min=18,max=99, message="Your age must be between 18 and 99")
        @View(R.id.edAge)
        private int age;
        
        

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

When you validate a single view using validateView() method, you will get in return a ConstraintSet object, which contains the isValid() method, this latter will return true if the view value passes all the constraints checks, otherwise it will return false. The getAllMessages() method returns a List of string containing the invalidated constraints messages.

*Validating multiple views*
To validate multiple views, just use the validateViews(View...views) method instead:

      @NotBank(message="Please type your credit card number")
        @CreditCard(message="Please enter a valid credit card number")
        @View(R.id.ccNumber)
        EditText creditCardNumber;

        @OnClick(R.id.payBtn)
        public void pay(){
             Validator validator = new Validator(this);
             ConstraintSetCollection csCollection = Validator.validateViews(name,age);
             if(csCollection.isValid()){
                 //... do something
             }
             else {
                List<String> errorMessages = ccCollection.getAllMessages();
                // show alerts...
             }
        }

    }

If you would like to get the ConstraintSet object for a specefic view, call the getViewConstraintSet(View view) method as the following example:

    ConstraintSet nameCS = csCollection.getViewConstraintSet(name);

### POJOs (JavaBeans) validation

The Validator class allows also to validate a JavaBean object, to do this you'll need to annotate the JavaBean class fields with the constraints' annotations as shown in the following example:

    import org.cleandroid.validation.annotation.*;
    
    public class Car{

        @NotBlank
        private String color;
        
        @NotBlank
        @Choice(choices={"Mercedes Benz", "Volkswagen", "BMW"}
        private String choice;

        @NotBlank
        @GreaterThanOrEqual(value=4)
        private int horsePower;

        // getters and setters
    }

Once you've got a car object to validate, use the Validator.validateBean(Object bean) method as the following:

    Car car = new Car();
    //Set some values...
    ConstraintSetCollection csCollection = Validator.validateBean(car);
    if(csCollection.isValid()){
        //... do something
    }
    else {
        List<String> errorMessages = ccCollection.getAllMessages();
        // show alerts...
    }

If you would like to get the ConstraintSet object for a specefic field/property, call the getPropertyConstraintSet(String propertyName) method as the following example:

    ConstraintSet horsePowerCS = ccCollection.getPropertyConstraintSet("horsePower");

###Creating your custom validator
Cleandroid validation engine is extensible! Yes you can create your own validator in a simple manner. First of all, you will need to create a specefic annotation as a constraint for your validator, next you'll need to create your validator class which must implements the CleandroidValidator interface and override its methods. Let's follow the NotBlank validator example:

The @NotBlank annotation:

    @Target(ElementType.FIELD)
    @Retention(RetentionPolicy.RUNTIME)
    public @interface NotBlank {
        public String message() default "This field cannot be left blank";
    }

The NotBlankValidator class:

import org.cleandroid.validation.CleandroidValidator;
import org.cleandroid.validation.annotation.NotBlank;

import java.lang.annotation.Annotation;

    public class NotBlankValidator implements CleandroidValidator {

        private NotBlank constraint;
	
        @Override
        public boolean isValid(Object value, Annotation constraint) {
            this.constraint = (NotBlank) constraint;
            return !String.valueOf(value).trim().isEmpty();
        }

        @Override
        public String getErrorMessage() {
            return this.constraint.message();
        }

    }

Finally, you'll need to register your validator, before using it, through the Validator.registerValidator(Class<? extends Annotation> annotationClass, Class<? extends CleandroidValidator> validatorClass) method:

    Validator.register(YourAnnotation.class, YourValidator.class);

