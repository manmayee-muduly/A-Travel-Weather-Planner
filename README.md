# A-Travel-Weather-Planner
Built a travel weather planner using the basic python loops by using the total distance, raining conditional and availability of vehicles
<br>
if not distance_mi:
    print(False)

elif distance_mi <= 1:
    if not is_raining :
        print(True)
    else :
        print(False)    

elif distance_mi > 1 and distance_mi <= 6:
    if has_bike and not is_raining:
        print(True)
    else:
        print(False)

elif distance_mi > 6:
    if has_car:
        print(True)
    elif has_ride_share_app:
        print(True)
    else:
        print(False)  




