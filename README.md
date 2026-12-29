# To_Do-list---first-project..
#this is my first project, uhhh I tired my best here.


tasks = []


def main_menu():
    flag = True

    while flag:

        print("\n1: Add to TODO")
        print("2: Delete from TODO")
        print("3: View TODO")
        print("4: EXIT")

        choice = input("Enter no. of selection: ")

        try:
            int(choice)
        except ValueError:
            print("Please enter a number of desired path")
            flag = True
        else:
            print("Choice accepted.. \n")
            flag = False


    return choice

#reaslising how useless this bit is
def main_men_choice_covert(tot_main_choice):
    if tot_main_choice == 1:
        print("Adding..")
    elif tot_main_choice == 2:
        print("Deleting..")
    elif tot_main_choice == 3:
        print("Veiwing..")
    elif tot_main_choice == 4:
        print("leaving..") 

def add_todo(task):
    flag = True

    while flag:
        try:
            task = input("Task: ")

            if task == "":
                print("Enter a task\n")
            else:
                tasks.append(task)
                add_another = input("Would you like to add another? Y/N: ").upper()
                
                if add_another != "Y" and add_another != "N":
                    print("Please enter either Y or N")
                        
                elif add_another == "Y":
                    print("Choice accepted..\n")
                    flag = True
                elif add_another == "N":
                    flag = False
        except KeyboardInterrupt:
            print("Refrain from doing so, try again")

def delete_task(tasks):
    subtract_tasks = tasks

    if len(tasks) == 0:
        print("Please enter something in your list. ")

  
    for task in subtract_tasks:
        delete_task = input(f"Delete '{task}'? (Y/N): ").upper()
        if delete_task != "Y" and delete_task != "N":
            print("Either Y/N: ")
        elif delete_task == "Y":
            tasks.remove(task)
        else:
            pass

def ViewList(tasks):
    tasks = tasks
    n = 0
    if len(tasks) == 0:
        print("Try putting something in your todo \n")

    for task in tasks:
        n += 1
        print(f"Task {n}: {task}\n")

def exit(leaving):
    leaving = "Thanks for using TODO!"
    print(leaving)


while True: #retruns to main menu until exit is clicked.
    main_men_choice = main_menu() #the choice is chosen from the main menu()
    if main_men_choice == "1": 
        task = main_men_choice_covert(tot_main_choice=main_men_choice) #the task is main men converter and the main place is what the menu chose
        add_todo(task) #after task is found, run the function
    elif main_men_choice == "2":
        delete_task(tasks)
    elif main_men_choice == "3":
        ViewList(tasks)
    elif main_men_choice == "4":
        leaving = main_men_choice_covert(tot_main_choice=main_men_choice)
        exit(leaving)
        break
