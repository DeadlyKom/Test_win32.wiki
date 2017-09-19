Изменить это ...
void System::RandSpeedball()
{
	int32_t m_speed_ball_x = Rand(MIN_SPEED_BALL, MAX_SPEED_BALL);
	int32_t m_speed_ball_y = Rand(MIN_SPEED_BALL, MAX_SPEED_BALL);

	m_direction_vector.cx = (m_direction_vector.cx > 0) ? m_speed_ball_x : - m_speed_ball_x;
	m_direction_vector.cy = (m_direction_vector.cy > 0) ? m_speed_ball_y : - m_speed_ball_y;
}
на это ...
void System::RandSpeedball()
{
	int32_t m_speed_ball = Rand(MIN_SPEED_BALL, MAX_SPEED_BALL);

	m_direction_vector.cx = (m_direction_vector.cx > 0) ? m_speed_ball : - m_speed_ball;
	m_direction_vector.cy = (m_direction_vector.cy > 0) ? m_speed_ball : - m_speed_ball;
}

Позволит, правильно двигаться мячу
