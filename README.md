with open("project.txt","w") as file:

    for i in range(3):
        name = input("Enter Name:")
        age = int(input("Enter Age:"))
        city = input("Enter City:")
        print("\n")
    
        file.write("\nName:" + name)
        file.write("\nAge:" + str(age))
        file.write("\nCity:" + city)
        file.write("\n\n")
    

    
with open("project.txt","r") as file:
    read = file.read()

search_name = input("Enter Student Name to Search:")
if search_name in read:
    print(search_name,"is found in the data !!")
else:
    print("No Results !!")
    
