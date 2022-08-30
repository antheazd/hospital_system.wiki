# main.rs
We are creating global variables which will store number of existing patients and doctors. This will help us provide unique id for everyone. This could also be done by using vector's .len() function.
```
//Global variable that increments when adding new doctor/patient instance
static mut EXISTING_PATIENTS: u64 = 0;  
static mut EXISTING_DOCTORS: u64 = 0;
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L6-L7

In main we are creating vectors which will dynamically store all doctor and patient instances.
```
fn main() {
    //Vectors in which we store new instances
    let mut patients: Vec<components::patient::Patient> = Vec::new();
    let mut doctors: Vec<components::doctor::Doctor> = Vec::new();
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L9-L12

Here we start a main menu loop which displays main menu and returns user input(function from components/display.rs)
```
//Main menu
    'main_menu: loop {
        let input = main_menu();
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L14-L16
display.rs:
```
//Display main menu design
pub fn main_menu() -> u32{
        println!("\n\n\n\n\n\n");
        println!("------------MAIN MENU------------");
        println!("|1) Patients menu               |");
        println!("|2) Doctors menu                |");
        println!("|1000) Exit program             |");
        println!("---------------------------------");
        input::input_num_u32(String::from("Choose option"))
}
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/display.rs#L3-L12

Scans users choice and if user chooses 1 patient menu from components/display.rs is displayed 
```
       //Scan users choice
        match input{
            1 => {
                'patients_menu: loop{
                    patients_menu();
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L18-L22
display.rs
```
//Display patients menu design
pub fn patients_menu() -> (){
    println!("\n\n\n\n\n\n");
    println!("---------------------------------");
    println!("|        Patients menu          |");
    println!("---------------------------------");
}
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/display.rs#L14-L20

Prints id, name and surname from every patient
```
                    //Print basic info from all patients
                    let iter = patients.iter();
                    for patient in iter{
                        patient.print_basic_info();
                    }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L24-L28
patient.rs:
```
    //Print patients basic info in all patients menu
    pub fn print_basic_info(&self){
        println!("({}) Patient {} {}", self.id, self.name.to_string().trim_end(), self.surname.to_string().trim_end()); //Trimming end to remove \n from end of String
    }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/patient.rs#L62-L65

Choose from given options 
```
                    let input = patients_menu_options();
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L29
display.rs:
```
pub fn patients_menu_options() -> u32{
    println!("---------------------------------");
    println!("|1) See patients info           |");
    println!("|2) Add diagnose                |");
    println!("|3) Add patient                 |");
    println!("|4) <-Back                      |");
    println!("|1000) <-Exit program           |");
    println!("---------------------------------");
    input::input_num_u32(String::from("Choose option")) //scan and return users choice
}
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/display.rs#L23-L32

If user chooses 1, scan patients id and when valid id is entered, print all info about the patient
User can go back to the patients menu by clicking 0
```
                    match input {
                        //Print all info about patient
                        1 => {
                            exit();
                            'print_info: loop{
                                let id = components::input::input_num_u64(String::from("Patient id"));


                                if id == 0{break 'print_info;}


                                //Iterator for patients vector
                                let iterator = patients.iter();
                                
                                for patient in iterator{   //Find patient from vec with matching id
                                    if patient.id_equal(id) {
                                        patient.print_info();
                                        break 'print_info;
                                }
                                println!("Patient not found");
                                }
                            }  
                        }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L31-L51
patient.rs
```
    pub fn print_info(&self)-> (){
        println!("({}) Patient {} {}", self.id, self.name.to_string().trim_end(), self.surname.to_string().trim_end());
        println!("Age: {}", self.age);
        println!("Height: {} cm", self.weight);
        println!("Weight: {} kg", self.height);
        println!("Address: {}", self.address.to_string().trim_end());
        println!("Phone number: {}", self.phone_number.to_string().trim_end());
        
        println!("Diagnoses: ");
        let borrowed_diagnose = self.diagnose.borrow_mut();  //Borrowing vector to display it
        let iter = borrowed_diagnose.iter();  //Vector iterator
        for p in iter {
            println!("{}", p.to_string().trim_end());}  //Display diagnose in a new line
    }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/patient.rs#L47-L60
display.rs:
```
//Display exit option
pub fn exit(){
    println!("---------------------------------");
    println!("|       Press 0 for exit        |");
    println!("---------------------------------");
}
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/display.rs#L54-L59

Option 2 finds patient by id and adds diagnose to diagnose vector
To break the find by id loop user can press 0
```
                        //Add patients diagnose
                        2 => {
                            exit();
                            'add_diagnose: loop{
                                let id = components::input::input_num_u64(String::from("Patient id"));


                                if id == 0{break 'add_diagnose;}


                                let iterator = patients.iter(); //Find patient from vec with matching id
                                for patient in iterator{
                                    if patient.id_equal(id) {
                                        patient.add_diagnosis();
                                        break 'add_diagnose;
                                }
                              }
                            }
                        }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L53-L69

patient.rs
```
    //Add diagnosis to patients diagnose vector 
    pub fn add_diagnosis(&self)-> (){
        let diagnose = input::input_str(String::from("Diagnose")); //Scan input diagnose


        self.diagnose.borrow_mut().push(String::from(diagnose)); //Push diagnose to diagnose vector
    }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/patient.rs#L67-L72

Option 3 calls functions from patient which builds another instance and adds it to the patients vector
```
                        3 => {
                            unsafe{EXISTING_PATIENTS += 1;} //Increments number of patients
                            unsafe{patients.push(components::patient::Patient::build_patient(EXISTING_PATIENTS));} //Add new patients to vector
                        }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L70-L73
```
    pub fn new(existing_patients: u64, name: String, surname: String,  age: u32, height: u32, weight: u32, phone_number: String, address: String)->  Patient {
       println!("Provided id: {}", existing_patients);
       Patient{ 
            id : existing_patients,
            name,
            surname,
            diagnose: RefCell::new(vec![]),
            age,
            height,
            weight,
            phone_number,
            address}
    }


    //Scan patients info and build an instance
    pub fn build_patient(id: u64) -> Patient{
        let name = input::input_str(String::from("Name")); //Scan name etc...
        let surname = input::input_str(String::from("Surname"));
        let age = input::input_num_u32(String::from("Age"));
        let height = input::input_num_u32(String::from("Height"));
        let weight = input::input_num_u32(String::from("Weight"));
        let phone = input::input_str(String::from("Phone"));
        let address = input::input_str(String::from("Address"));
        Patient::new(id,name, surname, age, height, weight, phone, address) //Build patient instance and return it
    }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/patient.rs#L20-L44

Other options in patients menu
Press 4 to go to the main menu
Press 1000 to exit program
For other inputs scan another time
```
                        4 => break 'patients_menu, //Go to main menu
                        1000=> break 'main_menu, //Exit program
                        _ => continue, //Counted as mistake in input and loops until user chooses one of options 
                    }


                }
            }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L74-L80

Doctors menu
Lists all doctors and their basic info, like in patients menu
```
            2 => {
                'doctors_menu: loop{
                    doctors_menu();


                    //Print basic info from all doctors
                    let iter = doctors.iter();
                    for doctor in iter{
                        doctor.print_basic_info();
                    }
                    
                    let input = doctors_menu_options();
                    match input {
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L81-L92
doctor.rs:
```
    //Print doctor basic info in all doctors menu
    pub fn print_basic_info(&self){
        println!("({}) Doctor {} {}", self.id, self.name.to_string().trim_end(), self.surname.to_string().trim_end()); //Trimming end to remove \n from end of String
    }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/doctor.rs#L50-L53
display.rs
```
//Display doctors menu design
pub fn doctors_menu() -> (){
    println!("\n\n\n\n\n\n");
    println!("---------------------------------");
    println!("|         Doctors menu          |");
    println!("---------------------------------");
}


//Display doctors menu options and return users choice
pub fn doctors_menu_options() -> u32{
    println!("---------------------------------");
    println!("|1) See doctor's info           |");
    println!("|2) Add doctor                  |");
    println!("|3) <-Back                      |");
    println!("|1000) <-Exit program           |");
    println!("---------------------------------");
    input::input_num_u32(String::from("Choose option")) //scan and return users choice
}
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/display.rs#L34-L51

Option 1 prints all informations about doctor with given id
```
                        1 =>{
                            exit();
                            'print_doc_info: loop{
                                let id = components::input::input_num_u64(String::from("Doctor's id"));


                                if id == 0{break 'print_doc_info;}


                                let iterator = doctors.iter(); //Iterator for doctors vector
            
                                for doctor in iterator{
                                    if doctor.id_equal(id) {  //Find doctor from vec with matching id
                                        doctor.print_info();
                                        break 'print_doc_info;
                                }
                              }
                              println!("Doctor not found");
                            }
                        }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L94-L111

Option 2 adds new doctor to doctors vector
```
                        2 => {
                            unsafe{EXISTING_DOCTORS += 1;} //Increments number doctors
                            unsafe{doctors.push(components::doctor::Doctor::build_doctor(EXISTING_DOCTORS));}   //Add new doctors to vector
                        }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L112-L115

Options 3 to go back to the main menu or 1000 to exit program
```
                        3 => break 'doctors_menu,  //Go to main menu
                        1000=> break 'main_menu,  //Exit program
                        _ => continue,  //Counted as mistake in input and loops until user chooses one of options 
                    }


                }
            }
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L116-L122

Main menu exit or continue scanning if user wants to go to the patient/doctor menu or exit
```
            1000 => break 'main_menu,  //Exit program
            _  =>  continue,  //Counted as mistake in input and loops until user chooses one of options 
        }
    }
}
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L125-L129

# components.rs
# components
## display.rs
## input.rs
## doctor.rs
## patient.rs

