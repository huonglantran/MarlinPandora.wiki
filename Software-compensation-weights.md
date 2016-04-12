The software compensation energy correction currently implemented in Pandora uses the local software compensation techniques, which means correcting for individual hit energy inside hadronic showers with different weight according to its energy density. 
The motivation for such a method is because typical hadronic showers compose of two different components: hadronic and electromagnetic sub-showers. 

The electromagnetic sub-showers are detected instantaneously via energy loss of electrons and photons in active medium. The hadronic sub-showers are partly detected via energy loss of charged hadrons, photons or neutrons and partly invisible due to some nuclear interactions, such as nuclear binding energy or target recoil, etc. This invisible part leads to a smaller response of calorimeters for hadronic showers. A smaller response on hadronic sub-showers results in a non-compensating calorimeter, non-linearity of hadronic calorimeter response and degradation of energy resolution. 

One can achieve compensation by modifying the design of the calorimeter or performing a software compensation offline. 

\begin{foo}
$E_{SC} = \sum_{hits} E_{ECAL}$
\end{foo}

