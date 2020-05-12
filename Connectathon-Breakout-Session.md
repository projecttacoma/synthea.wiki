# Resources

* [Synthea Developer Setup](https://github.com/synthetichealth/synthea/wiki/Developer-Setup-and-Running)
* [Generic Module Framework (GMF) Overview](https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework)
* [Synthea Module Builder App](https://synthetichealth.github.io/module-builder/)

# Hands-on Exercises

## Build a Simple Module for EXM130

Let's build a module that will generate some test patients for EXM130 - Colorectal Cancer Screening. We will focus on a module that produces patients such that:

* **Some** of the generated patients calculate into the numerator (e.g. they had a colonoscopy performed)
* **Some** of the generated patients calculate into the denominator/initial population (e.g. they had a qualifying outpatient encounter but no colonoscopy)

### Create a New Module

1) Navigate to the [Module Builder Web App](https://synthetichealth.github.io/module-builder) (Chrome or Firefox is best). When it prompts you to open an existing module, select **Examplitis**
2) Click **New Module** in the top left. You should see only two states in your module builder: **Initial** and **Terminal**
3) Change the name of your module by clicking the **Untitled** text and typing in **EXM130**

### Initial Population: Age and Encounter

From the [EXM130 CQL](https://github.com/DBCG/connectathon/blob/master/fhir4/input/pagecontent/cql/EXM130_FHIR4-7.2.000.cql), we have the following definition for the Initial Population of EXM130:

``` cql
define "Initial Population":
    Global."CalendarAgeInYearsAt"(FHIRHelpers.ToDate(Patient.birthDate), start of "Measurement Period") in Interval[50, 75]
        and exists AdultOutpatientEncounters."Qualifying Encounters"("Measurement Period")
```

In our module, we want to have states that accomplish the two pieces of criteria above:

* For the module, don't process any patients outside the age range 50-75
* Ensure that patients go through a qualifying encounter some of the time

#### Adding an Age Guard

**Guard** states in Synthea forbid a module from proceeding until a specific condition is met. In this case, we do not want to proceed with the module unless the patient is in the specified age range.

1) In the module builder, click on the **Initial** state
2) Click **+ Add State** in the top right. This will create a new state that is directly transitioned to from the initial state
3) In the state editor on the left side, click the **New_State** blue text to rename the state. Change the name to "**Age_Guard**"
4) Click on the blue "**simple**" text next to state type. We want to change this state type to be a **Guard**. Select that from the dropdown. New input options should appear
5) Change the condition type to "**And**", as we want two conditions to be met for the age range
6) Ensure the condition type for both conditions are "**Age**"
7) Change one box to be **Age >= 50 years**
8) Change the other box to be **Age <= 75 years**

Now, our module will not be processed unless a patient is in the valid age range

#### Adding an Encounter

In the CQL above, we also need the patient to have a qualifying outpatient encounter. We will use the SNOMED code **185465003: Weekend visit (procedure)**

1) Click on the **Age_Guard** state and click **+ Add State** in the top right
2) Name your state "**Outpatient_Encounter**
3) Change the state type to **Encounter**
4) Under **Code**, enter **185465003**
5) Under **Display**, enter **Weekend visit (procedure)**

Now, patients generated using this module should fall into the Initial Population for EXM130.

### Numerator: Colonoscopy Procedure

The last state we will need to add is a **Procedure** state where the patient will undergo a procedure that would land them in the numerator. We will use the SNOMED code **73761001: Colonoscopy**

``` cql
define "Numerator":
    exists "Colonoscopy Performed"
      or exists "Fecal Occult Blood Test Performed"
      or exists "Flexible Sigmoidoscopy Performed"
      or exists "Fecal Immunochemical Test DNA"
      or exists "CT Colonography Performed
```

1) Click on the **Outpatient_Encounter** state and click **+ Add State** in the top right
2) Name your state "**Colonoscopy**"
3) Change the state type to "**Procedure**"
4) For **Code**, enter **73761001**
5) For **Display**, enter **Colonoscopy**
6) (Optional) Duration is not necessary, so we can click "**(remove)**" under the default duration

Now, patients that pass through this module should land in the numerator. However, in this example, we do not want _all_ of the patients to land in the numerator. We can add a distributed transition from the Encounter state to ensure that the colonoscopy is only performed _some_ of the time:

1) Click on the **Outpatient_Encounter** state
2) At the bottom of the State Editor on the left side, change the transition type to **Distributed**
3) In the box that says **To: Colonoscopy**, change the weight to *0.75*. This means that when this module is processed, there is a 75% chance the patient will have the colonoscopy performed. (You will see red warning text that says "Weights do not add up to 100%." We will fix this)
4) Click on the **+** to add another transition.
5) Change **To:** to be **To: Terminal**. This transition will exit the module
6) Click on the **Change to Remainder** text. This transition should now have weight 25% and the warning text should go away

Now, there is a 75% chance that a patient gets the colonoscopy (numerator), and a 25% chance that they have the encounter without a colonoscopy (initial population/denominator).

### Wrapping Up

With this module, we now have the ability to generate some test patients for EXM130 on-demand using Synthea! You can click on the **Download** button in the top left, and the app will display the generated JSON of the module. We can download this file, and run patient generation in Synthea using Java in order to generate patients. Follow the [Developer setup and running guide](https://github.com/synthetichealth/synthea/wiki/Developer-Setup-and-Running) to see how to do so.

**Download and save your module to be able to refer back to it later if you wish**

## Bonus Exercise: Create a Module for EXM165

Using the lessons we've learned in the previous exercise, let's try to create a module based on the [CQL for EXM165](https://github.com/DBCG/connectathon/blob/master/fhir4/input/pagecontent/cql/EXM165_FHIR4-8.5.000.cql), again focusing on just the initial population, denominator, and numerator.

Remember to familiarize yourself with the states available in Synthea, listed on [this page](https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework%3A-States).

* For the initial population/denominator, we will need an essential hypertension diagnosis and an outpatient encounter
* For the numerator, we will need do perform a blood pressure reading. (HINT: the `MultiObservation` state in Synthea is very useful for observations that have multiple components. [Example](https://github.com/synthetichealth/synthea/wiki/Generic-Module-Framework%3A-States#multiobservation))

### Codes

Use the following codes for the states you build:

* SNOMED-CT 59621000: Essential Hypertension
* SNOMED-CT 185465003: Weekend Visit (Procedure)
* LOINC 85354-9: Blood Pressure
* LOINC 8480-6: Systolic Blood Pressure
* LOINC 8462-4: Diastolic Blood Pressure

(EXAMPLE ANSWER [HERE](https://github.com/projecttacoma/synthea/wiki/Bonus-Exercise-Answer))


