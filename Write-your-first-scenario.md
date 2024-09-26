Before you can write a scenario, make sure you finish [the Configuration](https://github.com/linagora/twake-selenium-appium/wiki/Configuration)

## Create feature files
- Create a directory to store the feature files. 
- You can use subdirectories to organize and group the files together.
- You can clone from an existing feature file.
- Do not create feature files directly in the `features` folder.
![image](https://github.com/user-attachments/assets/506424ec-fb61-4bb4-af26-29a9028f82e1)

## Using common steps
- You can write scenarios with predefined common steps, but these are not closely aligned with business language. Therefore, it's not recommended unless you're a developer, and the scenarios won't be reviewed by a BA or PO.
![image](https://github.com/user-attachments/assets/9b1ec54c-1983-4f41-bb0e-9e04e3c8e5ad)
Make sure to assign tags to your feature. If you want to run the feature you're working on, add the tag @wip and use the terminal to execute it:
  > mvn test -P wip 