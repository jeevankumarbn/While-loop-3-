bus_seat = 8

while bus_seat > 0:
    print("The available seats are: ",bus_seat) 
    booking = input("if you want to book seat tap (yes or no) ")

    if booking == "yes":
        bus_seat -= 1
        print("Seat is booked")
        
    else:
        print("seat is not booked")
print("Seat are filled fully")
