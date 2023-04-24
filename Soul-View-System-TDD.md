# Soul View

The soulview is one of the UI windows that displays information about a random SOUL within the afterlife.

Methods:

- **generateBelief(PlaneType plane):** Method that generates a random religious belief based off the current population.
- **generateZone(PlaneType plane):** Method that generates a random zone based off the current population.
- **generateRandSoul():** Method that generates a random soul with a random name, reward/punishment, time left on the plane, and religion.

The generateZone function gets the total population of a chosen plane and selects a random sin/virtue (based off of the plane) which is influenced by the spread of zones in that planes population.

    string SoulViewWindow::generateZone(PlaneType plane)
    {
        float total_souls_of_plane = (float)population_manager->GetTotalSoulsForPlane(plane);

        // Generate random number between 0-99
        float rand_perc = (rand() % 100) * 0.01f;
        int chosen_zone;
        float chance_track = 0;
        // Iterate through each zone chance
        for (int i = 0; i < 7; i++)
        {
            // Stack onto existing chance tracker
            chance_track += population_manager->GetZonePopulation(plane, ZoneType(i+1)) / total_souls_of_plane;
            // If above chance generate then select as chosen zone
            if (chance_track > rand_perc)
            {
                // But add 7 if it is heaven to offset where it checks in the array of zone names
                chosen_zone = plane == Heaven ? i+7 : i;
                return available_punishments[chosen_zone];
            }
        }
        return "ERROR";
    }

The generateBelief function gets the total population of a chosen plane and selects multiple random religious beliefs.

    string SoulViewWindow::generateBelief(PlaneType plane)
    {
        float total_souls_of_plane = population_manager->GetTotalSoulsForPlane(plane);

        float HAHA = population_manager->GetReligiousSpread(plane, 0) / total_souls_of_plane;
        float HOHO = population_manager->GetReligiousSpread(plane, 1) / total_souls_of_plane;
        float ALF = population_manager->GetReligiousSpread(plane, 4) / total_souls_of_plane;
        float SUMA = population_manager->GetReligiousSpread(plane, 6) / total_souls_of_plane;

        string temp_string;
        int temp_int;
        float rand_perc;

        // Generate first random belief
        rand_perc = (rand() % 100) * 0.01f;
        if (HAHA > rand_perc) { temp_int = 0; }
        else if (HAHA + HOHO > rand_perc) { temp_int = 1; }
        else
        {
            temp_int = plane == Heaven ? 3 : 2;
        }
        temp_string.append(beliefOne[temp_int]);

        // Generate second random belief
        rand_perc = (rand() % 100) * 0.01f;
        temp_int = ALF > rand_perc ? 0 : 1;
        temp_string.append(beliefTwo[temp_int]);

        // Generate third random belief
        rand_perc = (rand() % 100) * 0.01f;
        temp_int = SUMA > rand_perc ? 0 : 1;
        temp_string.append(beliefThree[temp_int]);

        return temp_string;
    }

The generateRandSoul function randomizes the name, plane, punishment/virtue, time left in the afterlife, and religion.

    void SoulViewWindow::generateRandSoul()
    {
        // Don't generate soul if there are none
        if (population_manager->GetTotalSouls() == 0) { return; }

        // Get random name out of name array
        string temp_string = random_names[std::rand() % random_names.size()];
        text_vec[0]->ChangeString(temp_string);

        float heaven_percentage = population_manager->GetTotalSoulsForPlane(Heaven) / (float)population_manager->GetTotalSouls();
        PlaneType hell_or_heaven;
        // If distribution is ONLY hell
        if (heaven_percentage == 0)
        {
            hell_or_heaven = Hell;
        }
        // If distribution is ONLY heaven
        else if (heaven_percentage == 100)
        {
            hell_or_heaven = Heaven;
        }
        else
        {
            // Otherwise get random chance of either plane
            float rand_perc = (rand() % 100) * 0.01f;
            if (heaven_percentage > rand_perc) { hell_or_heaven = Heaven; }
            else { hell_or_heaven = Hell; }
        }

        // Say random punishment or reward based off chosen plane
        switch (hell_or_heaven)
        {
        case Heaven: text_vec[1]->ChangeString("Rewarded for " + generateZone(hell_or_heaven)); break;
        case Hell: text_vec[1]->ChangeString("Punished for " + generateZone(hell_or_heaven)); break;
        }
        // Generate random duration of stay
        text_vec[2]->ChangeString("Years left at location: " + std::to_string(rand() % 950 + 50));
        // Generate random beleif out of percentage chances
        text_vec[3]->ChangeString("Believes in " + generateBelief(hell_or_heaven) + "ism");
    }

Here is the soul view after a random soul is generated.

![image](https://user-images.githubusercontent.com/95930453/233802930-93b8790c-97c2-458b-a783-36f6e591e881.png)

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Oscar Wilkinson