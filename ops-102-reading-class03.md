# Bios-Basic Input Output System (ROMBIOS) and CMOS-Complementary Metal Oxide Semiconductor
The BIOS is a system utility program which loads the OS when the computer turns on. It starts the functions that enable the user to actually use the computer. 

The operating system acts as an interface between hardware and applications. The OS must be completely loaded into the RAM to fully operate.  

The CPU’s (brain) job is to locate and initiate the OS process which is done with help from the BIOS. The BIOS is software is embedded on the ROM (read only) chip. It is firmware which is software that is embedded into a ROM chip – protects BIOS from virus. 

Booting process is the process of loading the OS into the main memory of RAM. This process ends when OS is completely loaded. The ROMBIOS needs info in order to locate and load the OS such as date, time and system user preferences. (provided by the CMOS). The ROMBIOS checks power supply, essential internal components, initiates booting sequence, provides and loads basic device drivers, locates OS and loads to into RAM, hands over system control to OS. 

The CMOS (Complementary Metal Oxide Semiconductor) is used to store critical data used by OS during booting process. It works together with the BIOS to load the OS. It is a small battery powered RAM memory – holds user settings and data for booting process. The user can edit the BIOS configuration settings by accessing the CMOS utility program. Resetting the CMOS can help resolve various issues such as the BIOS failing to load drivers which give basic hardware control. 
