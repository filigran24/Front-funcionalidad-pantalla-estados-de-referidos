La pantalla de Estado de Referidos debe tener la siguiente funcionalidad;

Se deben tener iconos de suma que funcionen como filtros al ser presionados:

In Progress: Suma de referidos con status In Progress, First Contact, TA Interview
Hired: Suma de referidos con status Hired
Rejected: Suma de los referidos con status Rejected
El conteo de los filtros se debe actualizar cada que cambia un estado.
Visualmente se debe mostrar si un filtro está activo o no con un sombreado.
El filtro debe ser de selección única, es decir que al hacer click en un icono se debe activar el filtro y los demás se desactivan. 

Se deben mostrar 20 registros por página.
<img width="1292" height="522" alt="image" src="https://github.com/user-attachments/assets/f16b8607-7ad4-4196-bf8c-454bfb1bb669" />
<img width="1321" height="527" alt="image" src="https://github.com/user-attachments/assets/a849a4b2-c79d-4922-aacb-7cc659c1faed" />
<img width="1329" height="519" alt="image" src="https://github.com/user-attachments/assets/cd5a6a92-e375-48bb-9d93-f75e4618da06" />

codigo js:
 useEffect(() => {
        let currentRejeted = 0;
        let currentHired = 0;
        let currentInprogres = 0;
        if (referrals && Array.isArray(referrals)) {
            referrals.forEach(referral => {
                if (referral.status === "Rejected") {
                    currentRejeted++;
                } else if (referral.status === "Hired") { // Usar else if para exclusividad si un referido solo puede tener un estado
                    currentHired++;
                } 
                // Considera si "In Progress" es mutuamente excluyente con los otros.
                // Si un referido no puede ser 'Hired' y 'In Progress' al mismo tiempo.
                else if (referral.status === "In Progress") { 
                    currentInprogres++;
                }
            });
        }
        setRejectedCount(currentRejeted);
        setHiredCont(currentHired);
        setInprogresCount(currentInprogres);
    }, []); 

div className='newfereral'> {/* Contenedor de los filtros y el botón New Referal */}
                {/* Grupo In Progress */}
                <div 
                    className={`status-group ${filterStatus === 'In Progress' ? 'active-filter  getBackgroundColor1' : ''}`}
                >
                    <img className='solamarillo' src={solamarillo} alt='' onClick={() => handleFilterClick('In Progress')} ></img>
                    <div className='text-and-count text'>
                        <p className="in_progres">In Progress</p>
                        <h4 className='count_inprogres contadores'>{inprogresCount}</h4>
                    </div>
                </div>

                {/* Grupo Hired */}
                <div 
                    className={`status-group ${filterStatus === 'Hired' ? 'active-filter  getBackgroundColor2' : ''}`}
                >
                    <img className='solzapote' src={solzapote} alt='' onClick={() => handleFilterClick("Hired")} ></img>
                    <div className='text-and-count text'>
                        <p className='hired_'>Hired</p>
                        <h4 className='hired_count contadores'>{hiredCount}</h4>
                    </div>
                </div>

                
                <div
                    className={`status-group ${filterStatus === 'Rejected' ? 'active-filter  getBackgroundColor3' : ''}`}
                >
                    <img className='estrella4' src={estrellla4} alt='' onClick={() => handleFilterClick("Rejected")}></img>
                    <div className='text-and-count text'>
                        <p className='rejected_'>Rejected</p>
                        <h4 className='count_rejected contadores'>{rejectedCount}</h4>
                    </div>
                </div>

                <img className='flecha2' src={flecha2} alt=''></img>
                <button className='button1' onClick={HandleFeferidosForm}>New Referral</button>
            </div>


