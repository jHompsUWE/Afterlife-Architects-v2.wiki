# Graphview

The graphview is one of the UI windows that displays graphs of population data, including relgious spread, belief spread and zone spread.

Attributes:

- **belief_bars_vec:** vector of pointers to ImageGO2D objects that represent the belief bars in the belief graph.
- **population_bars_vec:** vector of pointers to ImageGO2D objects that represent the population bars in the population graph.
- **religion_bars_vec:** vector of pointers to ImageGO2D objects that represent the religion bars in the religion graph.
- **cur_graph:** an enumeration value that represents the current graph being displayed.
- **population_manager:** pointer to a PopulationManager object.

Functions:

- **updateBeliefVisual:** updates the belief graph.
- **updatePopulationVisual:** updates the population graph.
- **updateReligionVisual:** updates the religion graph.

The belief section of the graphview contains the spread of complete beliefs within the afterlife, such as HOHOALFSUMA which is the belief of a SOUL that is in heaven or hell, believes in reincarnation and is punished/rewarded for multiple sins/virtues.

![image](https://user-images.githubusercontent.com/95930453/233799806-3f837b73-cc64-4f04-bb98-f9398ceb2344.png)

The religion section of the graphview contains the spread of individual religious sections within the afterlife, such as HOHO which is the belief of a SOUL that is in heaven or hell.

![image](https://user-images.githubusercontent.com/95930453/233799846-2e5110b1-0018-4b1e-afc0-855dfb1b9ed2.png)

The population section of the graphview contains the spread of sins/virtues within the afterlife, such as pride which is the blue zone within hell.

![image](https://user-images.githubusercontent.com/95930453/233799851-62adb1ec-512a-4cc6-9d33-11acf33c2481.png)

Each section is updated in similar methods.

The code for updating the belief visual is as follows:

    void GraphviewWindow::updateBeliefVisual()
    {
        updateBeliefSpread();
        Vector2 res_factor = window_res / base_resolution;
        for (int i = 0; i < 16; i++)
        {
            Vector2 new_pos;
            new_pos.x = window_pos.x + (95 + ((belief_amounts[i] * 2) * 98.5)) * res_factor.x;
            new_pos.y = window_pos.y + (45 + 11 * i) * res_factor.y;

            Vector2 new_scale;
            new_scale.x = belief_amounts[i] * max_belief_scales.x * res_factor.x;
            new_scale.y = max_belief_scales.y * res_factor.y;

            belief_bars_vec[i]->SetPos(new_pos);
            belief_bars_vec[i]->SetScale(new_scale);
        }
    }

The code for updating the relgion visual is as follows:

    void GraphviewWindow::updateReligionVisual()
    {
        updateBeliefSpread();
        Vector2 res_factor = window_res / base_resolution;
        for (int i = 0; i < 8; i++)
        {
            float percent_val = rel_spreads[i];
            Vector2 new_pos;
            new_pos.x = window_pos.x + (religion_bars_x[i]) * res_factor.x;
            new_pos.y = window_pos.y + (125 - percent_val * 35) * res_factor.y;

            Vector2 new_scale;
            new_scale.x = max_religion_scales.x * res_factor.x;
            new_scale.y = max_religion_scales.y * percent_val * res_factor.y;

            religion_bars_vec[i]->SetPos(new_pos);
            religion_bars_vec[i]->SetScale(new_scale);
        }
    }

The code for updating the population visual is as follows:

    void GraphviewWindow::updatePopulationVisual()
    {
        float total_pop = (float)population_manager->GetTotalSouls();
        Vector2 res_factor = window_res / base_resolution;
        for (int i = 0; i < 14; i++)
        {
            float percent_val = population_manager->GetZonePopulation(PlaneType(i % 2), ZoneType(1 + (int)i / 2)) / total_pop;
            Vector2 new_pos;
            new_pos.x = window_pos.x + (85 + (103.5 * percent_val)) * res_factor.x;
            new_pos.y = window_pos.y + (67 + 11 * i) * res_factor.y;

            Vector2 new_scale;
            new_scale.x = percent_val * max_population_scales.x * res_factor.x;
            new_scale.y = max_population_scales.y * res_factor.y;

            population_bars_vec[i]->SetPos(new_pos);
            population_bars_vec[i]->SetScale(new_scale);
        }
    }

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Oscar Wilkinson