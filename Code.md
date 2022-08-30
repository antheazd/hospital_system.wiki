# main.rs
We are creating global variables which will store number of existing patients and doctors. This will help us provide unique id for everyone. This could also be done by using vector's .len() function.
```
//Global variable that increments when adding new doctor/patient instance
static mut EXISTING_PATIENTS: u64 = 0;  
static mut EXISTING_DOCTORS: u64 = 0;
```
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L6-L7

Here we are creating vectors which will dynamically store all doctor and patient instances.
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L9-L12

Here we start a main menu loop which displays main menu function from components/display.rs
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/main.rs#L14-L19
display.rs:
https://github.com/antheazd/hospital_system/blob/c012285fe1f783870bd350969457243c8b1b408c/src/components/display.rs#L3-L12




# components.rs
# components
## display.rs
## input.rs
## doctor.rs
## patient.rs

