# projects
Advanced Numerological System Using Python

from datetime import datetime

# ----------------- CORE FUNCTIONS -----------------

def reduce_number(num):
    while num > 9 and num not in (11, 22, 33):
        num = sum(int(d) for d in str(num))
    return num

def validate_dob(dob):
    try:
        datetime.strptime(dob, "%d-%m-%Y")
        return True
    except ValueError:
        return False

def life_path_number(dob):
    digits = [int(d) for d in dob if d.isdigit()]
    return reduce_number(sum(digits))

def name_values():
    return {
        'A':1,'B':2,'C':3,'D':4,'E':5,'F':6,'G':7,'H':8,'I':9,
        'J':1,'K':2,'L':3,'M':4,'N':5,'O':6,'P':7,'Q':8,'R':9,
        'S':1,'T':2,'U':3,'V':4,'W':5,'X':6,'Y':7,'Z':8
    }

def destiny_number(name):
    values = name_values()
    total = sum(values[c] for c in name.upper() if c.isalpha())
    return reduce_number(total)

def soul_urge_number(name):
    values = name_values()
    vowels = "AEIOU"
    total = sum(values[c] for c in name.upper() if c in vowels)
    return reduce_number(total)

def personality_number(name):
    values = name_values()
    vowels = "AEIOU"
    total = sum(values[c] for c in name.upper() if c.isalpha() and c not in vowels)
    return reduce_number(total)

def personal_year_number(dob):
    current_year = datetime.now().year
    digits = [int(d) for d in dob if d.isdigit()]
    year_digits = [int(d) for d in str(current_year)]
    return reduce_number(sum(digits) + sum(year_digits))

# ----------------- DATA DICTIONARIES -----------------

meanings = {
    1: "Leader, confident, independent",
    2: "Diplomatic, cooperative, sensitive",
    3: "Creative, expressive, joyful",
    4: "Practical, disciplined, hardworking",
    5: "Adventurous, freedom lover",
    6: "Responsible, caring, family-oriented",
    7: "Spiritual, analytical, thinker",
    8: "Ambitious, powerful, success-driven",
    9: "Humanitarian, compassionate",
    11: "Highly intuitive, inspirational",
    22: "Master builder, big vision",
    33: "Spiritual healer, teacher"
}

future_issues = {
    1: "Ego conflicts, leadership pressure",
    2: "Emotional dependency, overthinking",
    3: "Lack of focus, mood swings",
    4: "Delays, hard struggles",
    5: "Instability, risky choices",
    6: "Family stress, responsibility burden",
    7: "Isolation, trust issues",
    8: "Money stress, power struggles",
    9: "Emotional loss, detachment",
    11: "Mental pressure, anxiety",
    22: "Heavy responsibilities",
    33: "Emotional exhaustion"
}

remedies = {
    1: "Wake up early, Surya ko jal dein.",
    2: "Meditation karein, emotional balance rakhein.",
    3: "Creative routine banayein.",
    4: "Patience aur discipline follow karein.",
    5: "Yoga aur travel planning sahi rakhein.",
    6: "Self-care aur boundaries zaroori.",
    7: "Spiritual practice aur journaling.",
    8: "Charity aur ethical work.",
    9: "Seva aur forgiveness practice.",
    11: "Daily meditation aur grounding.",
    22: "Stress management aur planning.",
    33: "Rest aur emotional healing."
}

lucky_details = {
    1: {"color": "Red", "day": "Sunday", "number": "1"},
    2: {"color": "White", "day": "Monday", "number": "2"},
    3: {"color": "Yellow", "day": "Thursday", "number": "3"},
    4: {"color": "Blue", "day": "Saturday", "number": "4"},
    5: {"color": "Green", "day": "Wednesday", "number": "5"},
    6: {"color": "Pink", "day": "Friday", "number": "6"},
    7: {"color": "Purple", "day": "Monday", "number": "7"},
    8: {"color": "Black", "day": "Saturday", "number": "8"},
    9: {"color": "Orange", "day": "Tuesday", "number": "9"},
    11: {"color": "Silver", "day": "Monday", "number": "11"},
    22: {"color": "Dark Blue", "day": "Saturday", "number": "22"},
    33: {"color": "White", "day": "Friday", "number": "33"}
}

career_paths = {
    1: ["Business, Leadership, Entrepreneurship"],
    2: ["Counseling, Diplomacy, HR, Hospitality"],
    3: ["Writing, Arts, Performance, Marketing"],
    4: ["Engineering, Banking, Administration"],
    5: ["Travel, Sales, Journalism, Adventure"],
    6: ["Teaching, Healthcare, NGO, Beauty"],
    7: ["Research, Spirituality, Analytics, Science"],
    8: ["Management, Law, Politics, Finance"],
    9: ["Social Work, Charity, Arts"],
    11: ["Consulting, Teaching, Spiritual Guidance"],
    22: ["Architecture, Large Projects, Visionary Work"],
    33: ["Healing, Counseling, Spiritual Teaching"]
}

love_compatibility = {
    1: {"best": [2,3,6,9], "average": [4,5,7], "difficult": [1,8]},
    2: {"best": [1,3,4,7], "average": [2,5,6], "difficult": [8,9]},
    3: {"best": [1,5,6,9], "average": [2,3,4], "difficult": [7,8]},
    4: {"best": [2,6,8], "average": [1,3,4], "difficult": [5,7,9]},
    5: {"best": [3,7,9], "average": [1,5,6], "difficult": [2,4,8]},
    6: {"best": [2,3,6,9], "average": [5,7], "difficult": [1,8]},
    7: {"best": [1,2,5], "average": [3,4,7], "difficult": [6,8,9]},
    8: {"best": [2,4,8], "average": [1,3,5], "difficult": [6,7,9]},
    9: {"best": [3,6,9], "average": [1,2,4], "difficult": [5,7,8]},
}

future_partner_traits = {
    1: ["Ambitious, Independent, Leader", "Loyal but Challenging"],
    2: ["Diplomatic, Caring, Family-Oriented"],
    3: ["Creative, Fun-loving, Expressive"],
    4: ["Stable, Practical, Responsible"],
    5: ["Adventurous, Freedom-Loving, Energetic"],
    6: ["Emotionally Mature, Caring, Loyal, Family-Oriented"],
    7: ["Spiritual, Analytical, Thoughtful"],
    8: ["Ambitious, Strong, Protective"],
    9: ["Compassionate, Humanitarian, Sensitive"],
}

marriage_timing = {
    1: (2025, 2026),
    2: (2026, 2027),
    3: (2026, 2028),
    4: (2027, 2029),
    5: (2025, 2028),
    6: (2027, 2028),
    7: (2028, 2030),
    8: (2027, 2029),
    9: (2026, 2028),
}

# ----------------- REPORT GENERATOR -----------------

def generate_full_report(name, dob):
    lp = life_path_number(dob)
    dn = destiny_number(name)
    su = soul_urge_number(name)
    pn = personality_number(name)
    py = personal_year_number(dob)

    marriage_years = marriage_timing.get(lp, (2027, 2029))
    report = f"""
 NUMEROLOGY REPORT
----------------------------------
Name: {name}
Date of Birth: {dob}

 Life Path Number: {lp}
Meaning: {meanings.get(lp)}
Future Problems: {future_issues.get(lp)}
Solution: {remedies.get(lp)}
Career Best For You: {', '.join(career_paths.get(lp, []))}
Lucky Color: {lucky_details.get(lp)['color']}
Lucky Day: {lucky_details.get(lp)['day']}
Lucky Number: {lucky_details.get(lp)['number']}

 Relationship Nature:
You are caring, loyal and emotional.
You give more than you receive.

Love Compatibility:
Best Match: {love_compatibility[lp]['best']}
Average: {love_compatibility[lp]['average']}
Difficult: {love_compatibility[lp]['difficult']}

 Future Partner Traits:
{', '.join(future_partner_traits.get(lp, []))}

Marriage Timing:
Strong chances between {marriage_years[0]} - {marriage_years[1]}

 Name & Date Remedies:
{remedies.get(lp)}

Personal Year ({datetime.now().year}): {py}
Focus on self-growth and healing.
Lucky Color (Year): {lucky_details.get(py)['color']}
Lucky Day (Year): {lucky_details.get(py)['day']}

----------------------------------
 Tip: Apni energy ko samajhna hi sabse badi remedy hai.
"""
    return report

def save_report(report):
    with open("full_numerology_report.txt", "w", encoding="utf-8") as f:
        f.write(report)
    print("\n Report saved as full_numerology_report.txt")

# ----------------- MAIN -----------------

def main():
    while True:
        print("\n ADVANCED NUMEROLOGY SYSTEM")
        print("1. Generate Full Report")
        print("2. Exit")

        choice = input("Choose option: ")

        if choice == "1":
            name = input("\nEnter full name: ")
            dob = input("Enter DOB (DD-MM-YYYY): ")

            if not validate_dob(dob):
                print(" Invalid Date Format!")
                continue

            report = generate_full_report(name, dob)
            print(report)

            save = input("Save report? (y/n): ")
            if save.lower() == "y":
                save_report(report)

        elif choice == "2":
            print(" Thank you for using Numerology System")
            break
        else:
            print("Invalid choice!")

# ----------------- RUN -----------------
main()
