This is a step-by-step guide to setup Atmel Studio 7.0 for programming NIBO Burger on a Windows 10 64 bit operating system. Please make sure to install the software as described [here]( https://github.com/pamasol/Lehrlingsprojekt-Nibo-Burger#installing-software) before following this guide.

## USBasp programmer

[USBasp](https://www.fischl.de/usbasp/) is a USB in-circuit programmer for Atmel AVR controllers. It simply consists of an ATMega88 or an ATMega8 and a couple of passive components. The programmer uses a firmware-only USB driver, no special USB controller is needed.

NIBO Burger comes with an integrated USBasp programmer. It contains mainly of an ATtiny44A. This microcontroller serves as programming interface (bootloader) for the main processor (ATmega16A) as well as charge controller.
To program the NIBO Burger in Atmel Studio, the USBasp programmer must be setup as follows.

1. Open Atmel Studio > Klick **Tools** > **External Tools...**

    ![01_tools_external_tools](https://user-images.githubusercontent.com/7021907/66304606-ece03f80-e8fd-11e9-9703-1f5a0dde468f.png)

2. Click **Add** button and fill in forms as shown below. Make sure **Use Output window** is checked. Click **OK** button in a second step.

    ![02_tools_external_tools](https://user-images.githubusercontent.com/7021907/66304607-ed78d600-e8fd-11e9-8409-3836b5b95306.png)

    Title: 
    ```
    USBASP
    ```

    Command: 
    ```
    C:\WinAVR-20100110\bin\avrdude.exe
    ```
    > Path to avrdude.exe parameter may differs on your operating system.

    Arguments:
    ```
    avrdude -c usbasp -p atmega16 -U flash:w:$(ProjectDir)Debug\$(TargetName).hex:i
    ```

3. Click **Tools** > **Customize**.

    ![03_customize](https://user-images.githubusercontent.com/7021907/66304608-ed78d600-e8fd-11e9-8e43-786487799952.png)

4. Click tab **Commands** and radio button **Toolbar**. Click drop down **Device and Debugger** as shown in screenshot below. Click button **Add Command...**. Look for category **Tools** and click **External Command 1**.

    ![04_customize](https://user-images.githubusercontent.com/7021907/66304609-ed78d600-e8fd-11e9-9e5d-d44a87e9808e.png)

5. If everything went well, button **USBASP** will be shown in the toolbar.

    ![14_button_toolbar](https://user-images.githubusercontent.com/7021907/66306564-3e8ac900-e902-11e9-9f91-c9b6a85b4c11.png)

## Creating a project

![05_new_project](https://user-images.githubusercontent.com/7021907/66304610-ed78d600-e8fd-11e9-930e-2eb99865ce3f.png)

![06_atmega](https://user-images.githubusercontent.com/7021907/66304611-ed78d600-e8fd-11e9-9b14-ba9ef78f9b6d.png)

![07_get_application_properties](https://user-images.githubusercontent.com/7021907/66304612-ee116c80-e8fd-11e9-82c8-ea2f90aa31a5.png)

![08_directories](https://user-images.githubusercontent.com/7021907/66304613-ee116c80-e8fd-11e9-961d-fd480fe22f2a.png)

![09_general](https://user-images.githubusercontent.com/7021907/66304614-ee116c80-e8fd-11e9-8052-0bf56151bbfb.png)

![10_libraries](https://user-images.githubusercontent.com/7021907/66304615-ee116c80-e8fd-11e9-856e-56b0212b2ab6.png)

![11_Add_Flower](https://user-images.githubusercontent.com/7021907/66304616-eeaa0300-e8fd-11e9-8576-626caffe4b13.png)

![12_Add_Flower](https://user-images.githubusercontent.com/7021907/66304617-eeaa0300-e8fd-11e9-945c-6b4b8500d993.png)

![13_Add_Flower](https://user-images.githubusercontent.com/7021907/66304618-eeaa0300-e8fd-11e9-9a1b-d0e7cdedbc78.png)