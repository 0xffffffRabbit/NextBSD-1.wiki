#Overview of writing an iflib driver

### Ensuring that your driver is picked and iflib has the necessary values for initial configuration


Declare your PCI IDs and device strings

    pci_vendor_info_t vendor_info_array[] = 
    {
        PVID(MY_VENDOR_ID, MY_DEVICE_ID_1, "MegaCorp(R) Petabit v1 Network Driver"),
        PVID(MY_VENDOR_ID, MY_DEVICE_ID_2, "MegaCorp(R) Petabit v2 Network Driver"),
        PVID_END
     };


  