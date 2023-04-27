# Button

The button is part of the User Interface (UI) and triggers events when pressed.

Attributes:

- **buttonBackGround:** vector of pointers to ImageGO2D objects that point to the buttons background image.
- **buttonText:** vector of pointers to TextGO2D objects that point to the text on the button 

Functions:
- **reSize:** updates the scale and position of the Button based on the screen resolution.
- **setPostion:** sets the position of the Button.
- **ReceiveEvents:** checks to see if an event is received and what type of event so it can send to the input manager.
- **MoveToBack:** moves the UI element down on the render order priority list.
- **MoveInFront:** moves the UI element up on the render order priority list.

The buttons are an element of the UI in Afterlife, and when pressed will send an event to the input manager and trigger an effect. buttons are built into almost every UI window, panel and a drop-down menu in Afterlife.     
     

there are 2 types of buttons and both share functionality from an inherited class but with slight differences, they need when made.

code showing the constructor of a button made with a text element.

                Button(Vector2 _buttonPosition, ID3D11Device* _d3dDevice,std::string
		_text,std::string _filepath,AL::EventType _event, Action1 _action1, Action2 _action2 ,Vector2 _setScale, bool priority = false)
			: UIButtonInterFace(_event), action_1(_action1), action_2(_action2)
		{
			//setup for button background
			buttonBackGround = new ImageGO2D(_filepath, _d3dDevice);
			buttonBackGround->SetOrigin(Vector2(0, 0));
			//buttonBackGround->SetScale(Vector2(_setScale));

			//sets res
			button_res = Vector2(buttonBackGround->GetRes().x
				* buttonBackGround->GetScale().x, buttonBackGround->GetRes().y
				* buttonBackGround->GetScale().y);
		
			button_pos = _buttonPosition - button_res/2;
			buttonBackGround->SetPos(button_pos);

			//setup button text
			buttonText = new TextGO2D(_text);
			buttonText->SetColour(Color((float*)&Colors::Black));
			buttonText->SetPos(Vector2(button_pos.x,button_pos.y));
			buttonText->SetScale(Vector2(_setScale));

			AL::NewEventManager::AddEventReceiver(priority, this, AL::EventType::event_cursor_move, AL::EventType::event_cursor_interact);
		};     

when the button is created it needs parameters to be input. The first parameter is the position of the button this allows the button to be placed anywhere that is needed on the UI element. Next, is the device this is an interface that is stored in the game data class so the button knows what the window belongs to. Then is the text which is what the button will say as a std::string class, after that is another string called path this is the location of the texture that the button used as the image of the button. Next are action 1 and action 2 they are both part of the event system and determine what type of action the button is doing being pressed or released. Next, is a vector 2 set scale; this allows the developer to set the scale of the button they want. Lastly is the priority bool this sets true when the button is on top of the rendering order.
this code allows a button to be made that does require a text string to be input on the creation of the button. 

code showing the constructor of a button made without a text element.

        Button(Vector2 _buttonPosition, ID3D11Device* _d3dDevice,std::string
	_filepath,AL::EventType _event, Action1 _action1, Action2 _action2, Vector2 _setScale, bool priority = false)
		: UIButtonInterFace(_event), action_1(_action1), action_2(_action2)
	{
		//setup for button background
		buttonBackGround = new ImageGO2D(_filepath, _d3dDevice);
		buttonBackGround->SetOrigin(Vector2(0, 0));
		buttonBackGround->SetScale(_setScale);
		//sets res
		button_res = Vector2(buttonBackGround->GetRes().x
			* buttonBackGround->GetScale().x, buttonBackGround->GetRes().y
			* buttonBackGround->GetScale().y);
	
		button_pos = _buttonPosition - button_res/2;
		buttonBackGround->SetPos(button_pos);

		AL::NewEventManager::AddEventReceiver(priority, this, AL::EventType::event_cursor_move, AL::EventType::event_cursor_interact);
	}

when this button is made it requires all the inputs of the first constructor but there is no input for the text objects of the UI.

code showing the resize event.

                void reSize(Vector2 game_res) override
		{
			//resizes background and text
			auto& resize_scale = buttonBackGround->ReSize(game_res.x, game_res.y);
			if(buttonText != nullptr)
			{
				buttonText->ReSize(game_res.x, game_res.y);
			}

			//Re-scale position and scale accordingly to make the button work in the UI 
			button_pos = button_pos * resize_scale;
			button_res = button_res * resize_scale;
			
		}

This function updates the size and position of the button based on the screen resolution.

code showing the set position function of the button UI object.

        void setPostion(Vector2 _new_pos) override
	{
		button_pos = _new_pos;
		buttonBackGround->SetPos(_new_pos);
	
		if(buttonText != nullptr)
		{
			buttonText->SetPos(_new_pos);
		}
	}

this code will set the position of the button base on the parameter set when the button is made it will also check what type oof constructor was used. 

code showing the received event function

        const bool& ReceiveEvents(const AL::Event& al_event) override
	{
		if(!interactable) return false;
		
		switch (al_event.type)
		{
		case AL::event_cursor_move:
			//Only when the cursor is moved update the position
			mouse_pos = Vector2{(float)al_event.cursor_moved.pos_x, (float)al_event.cursor_moved.pos_y};
			break;
			
		case AL::event_cursor_interact:
			//Checks if the button specified is being pressed
			if(al_event.cursor_interact.action == AL::Cursor::button_input1)
			{
				//If the button has been pressed, continue
				if(al_event.cursor_interact.active == true)
				{
					//Mouse pos is inside button? carry our action
					if(isInside(mouse_pos))
					{
						close_window = true;

						//Evaluates the correct event to generate, if the second value is int, it means it has to be
						//scrapped and the event will be generated with a single value
						if constexpr (std::is_same<Action2, int>::value)
						{
							AL::NewEventManager::GenerateEventSt(saved_event, action_1);
						}
						//If the first action is from the building system, generate a building event
						else if constexpr (std::is_same<Action1, AL::BuildSys::Section>::value)
						{
							AL::NewEventManager::GenerateEventSt(saved_event, (AL::BuildSys::Section)action_1,
								(StructureType)action_2, (ZoneType)action_2);
						}
						//For any other iteration generate a normal event
						else
						{
							AL::NewEventManager::GenerateEventSt(saved_event, action_1, action_2);
						}

						return true;
					}
				}
			}
			
			break;

		default:
			break;
		}

		return false;
	}

this switch statement controls what type of event is triggered and then sends that event onto the input system

code for changing the render order of the UI button

                void MoveInFront() override
		{
			AL::NewEventManager::IncreaseReceiverPrioritySt(this);
		}

		void MoveToBack() override
		{
			AL::NewEventManager::DecreaseReceiverPrioritySt(this);
		}

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Scott Knapp

