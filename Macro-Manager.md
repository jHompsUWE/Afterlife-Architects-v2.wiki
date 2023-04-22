# Macro Manager

The graphview is one of the UI windows that displays graphs of population data, including relgious spread, belief spread and zone spread.

Attributes:

- **rad_slider:** a slider instance that tracks the rad value.
- **population_manager:** pointer to a EconomyManager object.

Functions:

- **updateSlider(int perc_change):** updates the slider image.

The updateSlider function is called within the receive events function which is called upon button press that the window holds. The function updates the slider instance stored and moves the slider sprite with it's new position. This also updates the text on the window and sets the economy managers' rad value which links with the evolution of structures and the money production from SOULs.

void MacromanagerWindow::updateSlider(int perc_change)
{
    // Update position of slider handle
    image_vec[1]->SetPos(Vector2(rad_slider->updateSlider(perc_change, window_res.x), 0) + image_vec[1]->GetPos());

    // Update text and classes linked with RAD values
    int slider_percent = rad_slider->getPercent();
    text_vec[0]->ChangeString(std::to_string(100-slider_percent) + "%");
    text_vec[1]->ChangeString(std::to_string(slider_percent) + "%");
    economy_manager->SetRaD(slider_percent);
}

This is the final product of the macro manager.

![micro_window](https://user-images.githubusercontent.com/95930453/233803205-20306cf9-e100-4db3-937a-006c010d2f87.png)

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)

***
Worked on by Oscar Wilkinson